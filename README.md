# Modular Audio Transcription Pipeline

A zero-cost, offline-capable Python pipeline that converts short and multi-hour spoken audio files into structured, timestamped JSON transcripts using `faster-whisper` and `pydub`.

---

## 1. Overall Approach

The solution follows a **decoupled, 4-stage functional pipeline** designed to run locally with zero external API dependencies:
1. **Validate & Partition:** Inspect file integrity and route short files directly to inference while slicing long recordings into overlapping chunks.
2. **Decode & Normalize:** Convert diverse audio containers (`.wav`, `.mp3`, `.m4a`, `.flac`, `.ogg`, `.webm`) into a uniform 16 kHz mono `float32` PCM array.
3. **Transcribe with VAD:** Run local Whisper inference with Voice Activity Detection enabled and apply chunk time offsets.
4. **Deduplicate & Format:** Merge boundary overlaps and output a clean, timestamped JSON payload.

---

## 2. Key Design & Technical Decisions

* **Local `faster-whisper` (CTranslate2) over Cloud APIs / Vanilla Whisper:** Delivers 4x faster local inference with `int8` CPU quantization and zero per-minute API costs, while preserving data privacy.
* **Functional Design over Heavy OOP:** Uses plain, stateless functions and passes a single reusable `WhisperModel` instance, avoiding unnecessary class boilerplate while keeping stages independently testable.
* **Dual-Path Ingestion (Fast Path vs. Chunk Path):** Files within `chunk_duration_sec` bypass slicing (`is_temp=False`) to eliminate disk I/O overhead; longer files slice into overlapping `.wav` chunks (`is_temp=True`) with immediate temp-file cleanup to keep memory bounded.
* **`pydub` NumPy Array Decoding over PyAV Container Loading:** Decoding audio directly into a 16 kHz mono `float32` NumPy array avoids PyAV (`av>=14`) metadata compatibility crashes across Python 3.13 environments.
* **Silero VAD (`vad_filter=True`) + Overlap Deduplication:** Filters out silent gaps to prevent Whisper text hallucinations, while `2s` chunk overlaps paired with timestamp clamping (`max(start, last_end_time)`) prevent cut-off words at slice boundaries.

---

## 3. Code Structure & Implementation

Keep input audio files at the same directory level as the notebook for convenient relative path execution:

```text
├── transcribe_f0FMZg.ipynb      # Core modular transcription notebook
├── Thursday, 16h48m.m4a         # Sample audio placed at root level for direct path access
└── further_scope/               # Architectural blueprints (broad system design thoughts)
    ├── concurrency.md           # Rate limiting, singleflight coalescing, bulkheads, queues
    ├── retry_and_recovery.md    # Audio cleanup, chunk checkpointing, backoff, DLQ
    └── api_exposure.md          # Async FastAPI gateway, presigned uploads, SSE streaming
```

### Core Pipeline Functions
* `prepare_audio_chunks(file_path, chunk_duration_sec=600, overlap_sec=2)` — Validates file existence/format and returns either the direct file reference or temporary overlapping chunks.
* `load_whisper_model(model_size, device, compute_type)` — Initializes the CTranslate2 Whisper model once for single or batch reuse.
* `load_audio_array(file_path)` — Resamples and normalizes audio to 16 kHz mono `float32`.
* `transcribe_chunks(chunks, model, language)` — Runs inference per chunk, offsets timestamps, and deletes temporary chunk files in a `finally` block.
* `format_timestamped_segments(raw_results, language, total_duration_sec)` — Deduplicates overlapping boundary text and constructs the final JSON schema.
* `run_transcription_pipeline(...)` — Single callable entry point orchestrating all stages end-to-end.

---

## 4. Assumptions, Considerations & Trade-Offs

### Trade-Offs
* **Sequential Chunk Execution vs. Peak Throughput:** Chunks are processed sequentially (`for chunk in chunks:`) to keep CPU/RAM predictable on single-node machines; parallel map-reduce chunking is scoped for distributed deployment.
* **`pydub` In-Memory Slicing vs. Streaming FFmpeg:** Loading an entire multi-hour file into `AudioSegment` simplifies cross-format slicing in pure Python, at the trade-off of higher initial RAM usage compared to raw `ffmpeg` stream segmenting.
* **`base` Model + `int8` Quantization:** Prioritizes fast CPU inference and low memory footprint over the higher word-level accuracy of `large-v3` on GPU.

### Operational Considerations & Segmentation Behavior
* **Customizable Chunk Windows:** Both `chunk_duration_sec: int = 600` (10 mins) and `overlap_sec: int = 2` are configurable parameters to tune memory usage vs. boundary context.
* **Multi-Segment Output on Single Chunks:** Even when a short file runs as a single chunk, `WhisperModel` emits multiple timestamped segments due to:
  1. **Natural Pauses & Punctuation:** Learned timestamp tokens emitted at breaths and sentence breaks.
  2. **Silero VAD (`vad_filter=True`):** Automatic splitting across silent pauses (default `> 2000 ms`).
  3. **30-Second Receptive Field:** Whisper's encoder processes audio in maximum 30-second windows.
* **System Dependency:** Requires `ffmpeg` installed at the OS level for `pydub` format decoding.

---

## Quick Start

```bash
pip install --upgrade faster-whisper "av<14.0.0" pydub gTTS
```

```python
import json

whisper_model = load_whisper_model(model_size="base", device="cpu", compute_type="int8")

result = run_transcription_pipeline(
    audio_path="Thursday, 16h48m.m4a",
    model=whisper_model,
    chunk_duration_sec=600
)

print(json.dumps(result, indent=2, ensure_ascii=False))
```

---

## Future Scope (System Design Blueprints)

While not implemented in the standalone notebook above, broad architectural designs for scaling this pipeline into a resilient, multi-tenant production service are documented under `further_scope/`:

1. **Concurrency & Parallelism**
   * **Traffic Control & Isolation:** Ingress/egress Redis token-bucket rate limiters, semaphore bulkheads isolating local vs. cloud worker pools, priority queues (`<60s` fast lane vs. `>=60s` batch lane), and `503 + Retry-After` backpressure.
   * **Smart Routing & Deduplication:** Cross-provider routing (`least_latency`, `cost-based`, `usage-based-routing-v2`), `403` circuit breakers, `429` jittered exponential backoff, and SHA-256 singleflight coalescing via Redis locks.
   * **Compute & Storage Parallelism:** Presigned S3/MinIO uploads, intra-file map-reduce chunking, process-isolated models, GPU micro-batching (`BatchedInferencePipeline`), and `SIGTERM` checkpoint flushes.

2. **Retry & Fault Recovery**
   * **Audio & Payload Adaptation:** Vocal band-pass sharpening, loudness normalization, VAD noise/music trimming between words, sub-chunk downsizing, `max_tokens` increases, and 16 kHz mono PCM WAV transcoding fallback.
   * **Smart Retry & Fallback:** Jittered exponential backoff on `429`/`5xx` errors, cross-model/cross-provider fallback, and temperature stepping (`0.0` → `0.4`) with disabled previous-text conditioning to break hallucination loops.
   * **Prevention & Salvage:** Upfront `ffprobe` corrupt-file rejection (`400`), Redis/disk temporal chunk checkpointing, and Dead-Letter Queue (DLQ) partial transcript salvage with error timestamps.

3. **API Exposure**
   * **Asynchronous Job-Based REST API:** FastAPI + Redis + Worker Queue decoupling upload ingestion from heavy inference so HTTP calls never time out.
   * **Core Endpoints & Controls:** Presigned upload URLs (`POST /v1/uploads/presign`), idempotent job submission (`POST /v1/transcriptions`), checkpoint progress polling (`GET /v1/transcriptions/{job_id}`), live SSE segment streaming (`/stream`), checkpoint-based retries (`/retry`), and a `<2s` hybrid sync fast path.

### Detailed System Design Docs
* 📄 **[Concurrency & Parallel Execution Architecture](https://github.com/vaibhav-rj/Transcription/blob/main/further_scope/concurrency.md)**
* 📄 **[Retry & Fault Recovery Strategy](https://github.com/vaibhav-rj/Transcription/blob/main/further_scope/retry_and_recovery.md)**
* 📄 **[API Exposure & Service Contract](https://github.com/vaibhav-rj/Transcription/blob/main/further_scope/api_exposure.md)**
