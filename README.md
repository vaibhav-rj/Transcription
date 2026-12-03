# Modular Audio Transcription Pipeline

A lightweight, zero-cost, open-source Python pipeline that converts spoken audio files into structured, timestamped JSON transcripts using `faster-whisper` and `pydub`.

---

## Project Structure

Keep your sample audio files at the same directory level as the notebook for simple relative path execution:

```text
├── transcribe_f0FMZg.ipynb      # Core modular transcription notebook
├── sample_audio.m4a             # Place input audio files here (same level as notebook)
└── further_scope/               # System design & production scaling blueprints
    ├── concurrency.md           # Rate limiting, singleflight coalescing, bulkheads, queues
    ├── retry_and_recovery.md    # Audio cleanup, chunk checkpointing, backoff, DLQ
    └── api_exposure.md          # Async FastAPI gateway, presigned uploads, SSE streaming
```

---

## Pipeline Flow

The pipeline is organized into four functional stages without unnecessary OOP overhead:

1. **Acceptance & Chunk Preparation (`prepare_audio_chunks`)**
   * Validates file existence, non-zero size, and supported extensions (`.wav`, `.mp3`, `.m4a`, `.flac`, `.ogg`, `.webm`).
   * **Fast Path:** Passes files shorter than `chunk_duration_sec` directly without creating temporary files (`is_temp=False`).
   * **Chunk Path:** Splits long recordings into overlapping `.wav` slices (`is_temp=True`) to keep memory usage flat.
2. **Audio Decoding & Transcription (`load_audio_array` & `transcribe_chunks`)**
   * Normalizes audio into a **16 kHz mono `float32` NumPy array** via `pydub` (bypassing PyAV container version conflicts).
   * Runs local inference via `WhisperModel` with Silero VAD (`vad_filter=True`), offsets timestamps per chunk, and deletes temporary slice files immediately after processing.
3. **Timestamp Formatting & Deduplication (`format_timestamped_segments`)**
   * Removes duplicate phrases captured inside chunk overlap windows and outputs clean, rounded `start` and `end` timestamps alongside `full_text`.
4. **End-to-End Orchestration (`run_transcription_pipeline`)**
   * Exposes a single callable entry point that accepts an audio path and an optional pre-loaded `WhisperModel` instance for fast batch reuse.

---

## Key Configuration & Segmentation Behavior

### Customizable Chunk Parameters
Both slicing parameters in `prepare_audio_chunks` and `run_transcription_pipeline` can be tuned to match your hardware RAM and audio length:
* `chunk_duration_sec: int = 600` — Maximum duration (in seconds) before an audio file is split into chunks (default: 10 minutes).
* `overlap_sec: int = 2` — Overlap window (in seconds) between consecutive chunks so words spoken across slice boundaries are never cut off.

### Why a Single Chunk Still Produces Multiple Timestamped Segments
Even when a short audio file bypasses chunking (`1` single file/chunk), `faster_whisper.WhisperModel` splits the output into multiple timestamped segments due to three built-in mechanisms:
1. **Natural Pauses and Punctuation:** Whisper is trained to emit timestamp tokens whenever a speaker pauses, takes a breath, or finishes a sentence.
2. **Voice Activity Detection (`vad_filter=True`):** Silero VAD scans the audio array and cuts out silent gaps (by default, silences longer than 2,000 ms / 2 seconds), creating natural segment boundaries.
3. **The 30-Second Receptive Field:** Whisper's underlying encoder processes audio in maximum windows of 30 seconds, automatically segmenting speech within each window.

---

## Setup & Quick Start

### 1. Prerequisites
Ensure `ffmpeg` is installed on your system, then install the required Python packages:
```bash
pip install --upgrade faster-whisper "av<14.0.0" pydub gTTS
```

### 2. Run Inference
Place your audio file in the root directory alongside `transcribe_f0FMZg.ipynb` and run:

```python
import json

# Load model once for reuse
whisper_model = load_whisper_model(model_size="base", device="cpu", compute_type="int8")

# Transcribe short or multi-hour audio using a relative path
result = run_transcription_pipeline(
    audio_path="Thursday, 16h48m.m4a",
    model=whisper_model,
    chunk_duration_sec=600
)

print(json.dumps(result, indent=2, ensure_ascii=False))
```

### 3. Example Output
```json
{
  "language": "en",
  "duration_seconds": 24.71,
  "full_text": "Hello, there has been some significant developments...",
  "segments": [
    {
      "id": 0,
      "start": 0.34,
      "end": 6.34,
      "text": "Hello, there has been some significant developments..."
    }
  ]
}
```

---

## Further Scope (`further_scope/`)

System design extensions for scaling this pipeline from a local script to a multi-tenant cloud service are documented in the `further_scope/` folder:
* **Concurrency & Parallelism:** Redis token-bucket rate limiting, SHA-256 singleflight coalescing, semaphore bulkheads, priority queues (`<60s` vs. `>=60s`), and GPU micro-batching.
* **Retry & Fault Recovery:** Vocal band-pass sharpening, VAD noise/music trimming, temporal chunk checkpointing, exponential backoff with jitter, and Dead-Letter Queue (DLQ) partial salvage.
* **API Exposure:** Asynchronous FastAPI gateway (`202 Accepted`), presigned S3/MinIO uploads, SSE segment streaming, and checkpoint-based retry endpoints.

