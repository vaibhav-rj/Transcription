# Retry & Fault Recovery Strategy

This document defines the multi-stage recovery workflow for handling corrupt inputs, rate limits, model hallucinations, and worker interruptions.

## Fault Recovery State Machine

```mermaid
flowchart TD
    A[Incoming Audio Chunk] --> B{ffprobe Input Guardrail}
    B -->|Corrupt Header / Codec| C[Reject 400 Bad Request - No Retry]
    B -->|Valid| D[Primary Inference Execution]
    D -->|Success| E[Save Temporal Chunk Checkpoint to Redis]
    D -->|429 / 5xx Transient Error| F[Exponential Backoff with Jitter]
    D -->|Stall / Repetition Loop| G[Parameter Relaxation: Temp 0.0 -> 0.4 + Disable Prev Context]
    D -->|Decode / Noise Failure| H[Audio Cleanup: Vocal Band-Pass, VAD Trim, 16kHz PCM WAV]
    F & G & H --> I{Retry Budget Left?}
    I -->|Yes - Same Backend| D
    I -->|Yes - Backend Exhausted| J[Cross-Model / Cross-Provider Fallback + Sub-Chunk Split]
    J --> D
    I -->|No - Max Retries Hit| K[Route Chunk to Dead-Letter Queue DLQ]
    K --> L[Return Partial Salvage Transcript with Error Timestamps]
```

## Recovery & Resilience Mechanisms

### 1. Audio & Payload Adaptation on Retry
* **Vocal Sharpening & Noise/Music Trimming:** Apply vocal band-pass filtering, loudness normalization, and VAD trimming of intermittent noise/music between spoken words to shrink input context and boost clarity.
* **Chunk Downsizing & `max_tokens` Increase:** Split failing long segments into smaller sub-chunks to reduce input context while raising `max_tokens` (`max_new_tokens`) to prevent output truncation.
* **Clean PCM Transcoding Fallback:** Re-encode problematic codecs or variable-bitrate streams into standard 16 kHz mono WAV before retrying inference.

### 2. Smart Retry & Fallback Mechanics
* **Exponential Backoff with Jitter:** Retry transient rate-limit (`429`) and server (`5xx`) errors using randomized exponential delays to prevent synchronized retry storms.
* **Cross-Model / Cross-Provider Fallback:** Route repeatedly failing chunks to an equitable parity model or secondary provider when one backend stalls or fails.
* **Parameter Relaxation (Temperature Fallback):** Retry stuck or repetitive segments by stepping `temperature` upward (`0.0` → `0.2` → `0.4`) and disabling previous-text conditioning to break loops.

### 3. Failure Prevention, Checkpointing & Recovery
* **Input Guardrail for Corrupt Payloads:** Validate file headers and codecs upfront (`ffprobe`) to reject corrupt `400` inputs immediately without wasting retries.
* **Temporal Chunk Checkpointing:** Save every completed segment to Redis or disk so retries resume strictly from the failed chunk rather than restarting the whole file.
* **Dead-Letter Queue (DLQ) & Partial Salvage:** Send permanently failed chunks to a DLQ after max retries while returning partial transcripts with flagged error timestamps.
