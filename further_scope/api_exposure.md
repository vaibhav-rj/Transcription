# API Exposure & Service Contract

The pipeline is exposed as an **Asynchronous Job-Based REST API** (FastAPI + Redis + Worker Queue) so heavy inference, chunking, and retries never block HTTP connections.

## End-to-End API Sequence

```mermaid
sequenceDiagram
    actor Client
    participant API as FastAPI Gateway
    participant S3 as Object Storage (S3/MinIO)
    participant Redis as Redis (Cache / Checkpoints / Queues)
    participant Worker as Transcription Worker

    Client->>API: POST /v1/uploads/presign
    API-->>Client: 200 OK (presigned_url, audio_uri)
    Client->>S3: PUT Audio File directly
    Client->>API: POST /v1/transcriptions (audio_uri, sha256, Idempotency-Key)
    API->>Redis: Check Rate Limit & SHA-256 Singleflight
    alt Cache Hit
        API-->>Client: 200 OK (Timestamped JSON)
    else Short Audio Fast Path (< 2s)
        API->>Redis: Enqueue to Fast Lane
        Worker->>Redis: Process & Store Result
        API-->>Client: 200 OK (Timestamped JSON)
    else Async Batch / Long Audio
        API->>Redis: Enqueue to Batch Queue
        API-->>Client: 202 Accepted (job_id, poll_url)
        Worker->>S3: Stream Audio Chunks
        loop Per Chunk
            Worker->>Redis: Save Checkpoint & Publish SSE Event
        end
        Client->>API: GET /v1/transcriptions/{job_id} (or /stream)
        API-->>Client: 200 OK (Completed or Partial Salvage JSON)
    end
```

## Core API Endpoints

| Method & Path | Purpose | Status Codes |
| :--- | :--- | :--- |
| **`POST /v1/uploads/presign`** | Issues a presigned S3/MinIO URL so clients upload large media directly to storage without tying up API servers. | `200`, `429` |
| **`POST /v1/transcriptions`** | Validates input (`ffprobe` + rate limits), checks SHA-256 singleflight cache, routes to fast (`<60s`) or batch (`>=60s`) queues, and returns a `job_id`. | `200` (Cache/Fast), `202` (Queued), `400`, `429`, `503` |
| **`GET /v1/transcriptions/{job_id}`** | Polls live chunk-checkpoint progress (`queued`, `processing`, `partial`, `completed`, `failed`) and returns the Pydantic-validated timestamped JSON. | `200`, `404` |
| **`GET /v1/transcriptions/{job_id}/stream`** | Streams timestamped segments in real time via Server-Sent Events (SSE) as parallel chunks finish. | `200` (SSE Stream), `404` |
| **`POST /v1/transcriptions/{job_id}/retry`** | Resumes a `failed` or `partial` job from its last saved chunk checkpoint with vocal cleanup, VAD trimming, or cross-provider fallback enabled. | `202`, `404`, `409` |

## API Gateway & Delivery Controls
* **Ingress Guardrails & Backpressure:** Enforces Redis token-bucket rate limits, rejects corrupt files upfront (`400 Bad Request`), and returns `429` or `503 + Retry-After` when worker queues saturate.
* **Idempotency & Singleflight:** Requires an `Idempotency-Key` / file `sha256` so duplicate concurrent requests attach to one active job instead of spawning redundant compute.
* **Hybrid Sync/Async Fast Path:** Optionally waits up to 2 seconds on short fast-lane files to return `200 OK` immediately, falling back to `202 Accepted` + Webhook/Polling for longer audio.
* **Partial Salvage Contract:** Returns completed segments alongside flagged error timestamps whenever a chunk hits the Dead-Letter Queue (DLQ) after max retries.
