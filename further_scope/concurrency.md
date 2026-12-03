# Concurrency & Parallel Execution Architecture

This document outlines the production architecture for handling high-concurrency audio uploads across hybrid (local GPU/CPU + cloud API) deployments.

## System Flow Diagram

```mermaid
flowchart TD
    A[Client Audio Upload] --> B[Presigned S3 / MinIO Storage]
    B --> C[API Gateway: Ingress Rate Limiter & ffprobe Guardrail]
    C -->|Queue Full| D[503 Service Unavailable + Retry-After]
    C -->|Valid| E{SHA-256 Singleflight Lock}
    E -->|Cache Hit / In-Flight| F[Subscribe & Return Cached Transcript]
    E -->|Cache Miss| G{Audio Duration Check}
    G -->|< 60s| H[Fast-Lane Queue]
    G -->|>= 60s| I[Batch Queue: Intra-File Map-Reduce]
    H & I --> J[Semaphore Bulkheads & Cross-Provider Router]
    J --> K[Local GPU Pool: Process Isolation + BatchedInferencePipeline]
    J --> L[Cloud Burst APIs: Circuit Breaker 403 + Jitter Backoff 429]
    K & L --> M[Temporal Chunk Checkpointing & Pydantic Validation]
    M --> N[Store in Redis Cache & Notify Callers]
```

## Core Concurrency Pillars

### 1. Traffic Control & Isolation
* **Ingress & Egress Rate Limiter (Redis Token Bucket):** Caps incoming user upload bursts at the gateway and keeps outgoing cloud API calls within vendor limits.
* **Semaphores & Bulkhead Isolation:** Splits workers into isolated resource pools so a failing or slow backend never starves the rest of the system.
* **Priority Lanes:** Separates short audio (`< 60s`) from long audio (`>= 60s`) queues so quick clips never wait behind multi-hour files.
* **Backpressure (`503` + `Retry-After`):** Rejects incoming uploads cleanly when queues are full instead of crashing workers with out-of-memory errors.

### 2. Smart Routing & Resilience
* **Cross-Provider Router (`least_latency` / `cost-based` / `usage-based-routing-v2`):** Routes traffic across independent providers (Local GPU, Groq, OpenAI) with separate account quota pools.
* **Circuit Breaker (for `403` Errors):** Immediately blocks traffic to a failing or unauthorized provider key and fails over to healthy backends.
* **Exponential Backoff with Jitter (for `429` Errors):** Adds randomized retry delays on rate-limited calls to prevent synchronized traffic spikes.

### 3. Deduplication, Recovery & Guardrails
* **Singleflight Coalescing (SHA-256 + Redis Lock):** Transcribes duplicate concurrent uploads of the same audio file once and shares the cached result with all callers.
* **Temporal Checkpointing & Graceful Shutdown:** Saves completed chunks to Redis/disk (and flushes on `SIGTERM`) so crashed jobs resume from the last good slice.
* **Input & Output Guardrails (`ffprobe` + Pydantic):** Blocks corrupt files at upload and validates output timestamps and JSON schemas before caching.

### 4. Compute & Storage Parallelism
* **Presigned Object Storage Offloading (S3 / MinIO):** Routes large uploads directly to cloud storage so API servers stay free of heavy file transfers.
* **Intra-File Parallel Chunking (Map-Reduce):** Splits a single long audio file across multiple workers to transcribe chunks simultaneously before merging.
* **Process Isolation & Micro-Batching (`BatchedInferencePipeline`):** Runs one model per process for thread safety and batches segments together on GPUs for higher throughput.
