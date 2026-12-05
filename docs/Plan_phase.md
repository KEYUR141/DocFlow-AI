# DocFlow AI — Phased Build & Learning Plan

> **Goal:** Build a production-grade, multi-tenant async document-intelligence and evaluated RAG backend **one small layer at a time** — combining **Backend Systems** depth and **AI Engineering** depth.

---

## Why This Project Stands Out

A basic RAG tutorial is ~50 lines of Python (`load PDF -> embed -> vector search -> LLM`).
**DocFlow AI** stands out because each step adds a real-world production concept:

- **Backend Systems Depth:** async worker queues (ARQ), retries & Dead-Letter Queue (DLQ), `Idempotency-Key` + SHA-256 deduplication, multi-tenant isolation, Redis sliding-window rate limiting, $O(1)$ versioned cache invalidation, PostgreSQL HNSW/GIN indexing, CI/CD, and load testing.
- **AI Engineering Depth:** hybrid search (dense vector + lexical full-text fused with Reciprocal Rank Fusion), strict Pydantic citations, confidence-based abstention guardrails, SSE streaming, Langfuse tracing, and automated retrieval/faithfulness evals.

---

## Target Folder Structure

```text
docflow-ai/
├── docs/
│   └── Plan_phase.md            # This phased build & learning guide
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI entrypoint, lifespan (DB/Redis/ARQ pools), middleware
│   ├── config.py                # Pydantic BaseSettings (.env config, thresholds, keys)
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py              # X-API-Key auth -> tenant context, DB session, rate limiter
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── health.py        # GET /v1/health (DB + Redis readiness probe)
│   │       ├── documents.py     # POST /v1/documents, GET /v1/documents, DELETE /v1/documents/{id}
│   │       ├── jobs.py          # GET /v1/jobs/{job_id}
│   │       └── query.py         # POST /v1/query, POST /v1/query/stream (SSE)
│   ├── db/
│   │   ├── __init__.py
│   │   ├── session.py           # Async SQLAlchemy engine & async_sessionmaker
│   │   └── models.py            # ORM models: tenants, documents, ingestion_jobs, chunks
│   ├── schemas/                 # Pydantic request/response DTOs (separate from ORM models)
│   │   ├── __init__.py
│   │   ├── documents.py
│   │   ├── jobs.py
│   │   └── query.py
│   ├── services/                # Reusable business logic (shared by API & workers)
│   │   ├── __init__.py
│   │   ├── storage.py           # File save/read/delete abstraction (local disk -> S3/GCS ready)
│   │   ├── embeddings.py        # 768-dim embedding provider interface (Gemini / local / mock)
│   │   ├── llm.py               # LLM provider interface (Gemini / OpenAI-compatible / mock)
│   │   ├── retrieval.py         # Hybrid search (HNSW + GIN) + RRF fusion
│   │   ├── generation.py        # Grounded LLM + strict Pydantic citations + abstention guardrail
│   │   ├── cache.py             # Tenant-scoped versioned Redis query cache + O(1) invalidation
│   │   └── tracing.py           # Langfuse instrumentation wrapper (no-op when disabled)
│   └── workers/
│       ├── __init__.py
│       ├── arq_worker.py        # ARQ WorkerSettings, startup/shutdown, retry & DLQ logic
│       └── ingestion.py         # Parse (PyMuPDF + OCR hook) -> chunk -> embed -> pgvector upsert
├── alembic/                     # Database & index migrations (HNSW, GIN, B-tree)
├── evals/
│   ├── golden_dataset.jsonl     # 30-50 curated (question, expected_doc/chunk, reference_answer)
│   └── run_evals.py             # Recall@5, MRR, Faithfulness %, p95 latency, est. cost / 1k queries
├── loadtests/
│   └── locustfile.py            # Uncached vs. Redis-cached RPS & p95 latency benchmark
├── tests/                       # Unit & integration tests (mocked LLM/embeddings)
├── docker-compose.yml           # api, worker, postgres (pgvector), redis
├── Dockerfile
├── pyproject.toml
├── .env.example
└── .github/workflows/ci.yml     # ruff lint + pytest on every push/PR
```

---

## High-Level System Flows

### 1. Request Gate (All Protected `/v1/*` Routes)
1. **Authenticate:** Hash `X-API-Key` (SHA-256) -> look up `tenants.api_key_hash` -> resolve `tenant_id`.
2. **Rate Limit:** Check Redis sliding window (`rl:{tenant_id}`). If exceeded -> `429 Too Many Requests` + `Retry-After`.

### 2. Async Document Ingestion Flow (`POST /v1/documents`)
```text
Client (X-API-Key + Idempotency-Key + file)
  -> Check (tenant_id, idempotency_key) -> if exists, return existing job_id
  -> Hash file (SHA-256) -> check (tenant_id, content_sha256) -> deduplicate if exists
  -> Save raw file via storage service
  -> DB transaction: insert documents(PENDING) + ingestion_jobs(QUEUED) -> commit
  -> Enqueue ARQ job in Redis -> return 202 Accepted

ARQ Worker (background)
  -> Mark job PROCESSING, increment attempts
  -> Parse file (PyMuPDF for PDF + OCR/VLM fallback hook; plain text for MD/TXT)
  -> Chunk text (track chunk_index, page_number, metadata)
  -> Batch embed chunks (768-dim)
  -> Upsert chunks into PostgreSQL (content_tsv auto-generated)
  -> Mark document INDEXED & job COMPLETED
  -> INCR cache_version:{tenant_id} in Redis (O(1) cache invalidation)
  -> On error: retry up to 3x with exponential backoff -> permanent failure -> DEAD_LETTER
```

### 3. Hybrid RAG Query Flow (`POST /v1/query` & `POST /v1/query/stream`)
```text
Client (X-API-Key + query)
  -> Start Langfuse trace
  -> Span 1 (cache_lookup): check qcache:{tenant_id}:v{cache_version}:{query_hash}
  -> Span 2 (hybrid_retrieval):
       - Dense search: pgvector HNSW (tenant-filtered, top 20)
       - Lexical search: tsvector GIN plainto_tsquery (tenant-filtered, top 20)
       - Fuse with Reciprocal Rank Fusion (RRF, k=60) -> top K chunks
  -> Guardrail: if top score < threshold -> needs_human_review=True + safe abstention
  -> Span 3 (llm_generation):
       - /v1/query: strict Pydantic response with citations -> write to Redis cache
       - /v1/query/stream (SSE): event: citations -> event: token -> event: done
  -> Flush Langfuse trace
```

---

## Step-by-Step Build Roadmap

Focus on **one step at a time**. Don't move to the next step until the current step's **Done when** checkpoint passes.

### Phase 1 — Backend Foundation *(No AI yet)*

- [ ] **Step 1: App Skeleton & Health Check**
  - **Build:** `app/config.py`, `app/main.py`, `app/api/v1/health.py`, `.env.example`.
  - **Learn:** Clean FastAPI project layout, `APIRouter`, and `.env` management with `pydantic-settings`.
  - **Done when:** `uv run uvicorn app.main:app --reload` starts cleanly and `GET /v1/health` returns `200 OK`.

- [ ] **Step 2: Database, Redis & Migrations**
  - **Build:** `docker-compose.yml` (PostgreSQL 16 + `pgvector`, Redis 7), `app/db/session.py`, `app/db/models.py`, initial Alembic migration (tables + HNSW, GIN, composite B-tree indexes).
  - **Learn:** Async SQLAlchemy 2.0 + `asyncpg`, `pgvector`, generated `tsvector` columns, and Alembic migrations.
  - **Done when:** `alembic upgrade head` creates all 4 tables + indexes and `GET /v1/health` verifies live DB + Redis connections.

- [ ] **Step 3: Multi-Tenant API-Key Auth**
  - **Build:** `X-API-Key` auth dependency in `app/api/deps.py` + a small helper script to seed a test tenant.
  - **Learn:** Never storing raw API keys (SHA-256 hashing) and injecting `current_tenant` via FastAPI `Depends`.
  - **Done when:** Missing/invalid `X-API-Key` returns `401`; valid key resolves the tenant context.

---

### Phase 2 — Async Ingestion Pipeline *(Backend Systems Depth)*

- [ ] **Step 4: Idempotent Document Upload & Job Status API**
  - **Build:** `app/services/storage.py`, `app/schemas/documents.py`, `app/schemas/jobs.py`, `app/api/v1/documents.py` (`POST`, `GET`, `DELETE`), `app/api/v1/jobs.py` (`GET /v1/jobs/{job_id}`).
  - **Learn:** `Idempotency-Key` safe retries, `(tenant_id, content_sha256)` deduplication, pagination, cascade deletes, and `202 Accepted`.
  - **Done when:** Re-sending the same `Idempotency-Key` returns the same `job_id`, and uploading the same file twice does not create duplicate documents.

- [ ] **Step 5: Background Worker (ARQ)**
  - **Build:** `app/services/embeddings.py` (provider interface), `app/workers/arq_worker.py`, `app/workers/ingestion.py`.
  - **Learn:** Async worker queues on Redis, PDF parsing with PyMuPDF (+ OCR/VLM fallback hook), text chunking, batch embeddings, exponential backoff retries (up to 3x), and `DEAD_LETTER` handling.
  - **Done when:** Uploading a PDF/MD/TXT automatically populates `chunks` with 768-dim vectors + `content_tsv` and marks the job `COMPLETED`.

---

### Phase 3 — Smarter RAG *(AI Engineering Depth)*

- [ ] **Step 6: Hybrid Search + RRF**
  - **Build:** `app/services/retrieval.py` (HNSW dense search + `tsvector` GIN lexical search + RRF fusion with $k=60$).
  - **Learn:** Why vector-only search fails on exact keywords/IDs, and how RRF combines dense and lexical rankings cleanly.
  - **Done when:** A query returns tenant-isolated, RRF-ranked chunks from PostgreSQL.

- [ ] **Step 7: Grounded Citations, Guardrails & SSE Streaming**
  - **Build:** `app/services/llm.py` (provider interface), `app/services/generation.py`, `app/schemas/query.py`, `app/api/v1/query.py` (`POST /v1/query` & `POST /v1/query/stream`).
  - **Learn:** Strict Pydantic structured outputs for citations (`document_id`, `chunk_id`, `page`, `quote`, `score`), confidence threshold abstention (`needs_human_review = true`), and Server-Sent Events (`citations` -> `token` -> `done`).
  - **Done when:** In-domain questions return grounded citations and out-of-scope questions safely abstain without hallucinating.

---

### Phase 4 — Production Polish & Proof *(What Makes It Stand Out)*

- [ ] **Step 8: Redis Sliding-Window Rate Limiter & Versioned Query Cache**
  - **Build:** Rate limiter in `app/api/deps.py` (`429` + `Retry-After`) and `app/services/cache.py` (`cache_version:{tenant_id}` bumped on ingestion completion and document deletion).
  - **Learn:** Redis sorted-set sliding windows and $O(1)$ cache invalidation without scanning keys.
  - **Done when:** Exceeding the limit returns `429`, repeated queries return `cache_hit: true`, and uploading/deleting a doc immediately invalidates stale cached answers.

- [ ] **Step 9: Observability (Langfuse) & Automated Eval Harness**
  - **Build:** `app/services/tracing.py` (spans for `cache_lookup`, `hybrid_retrieval`, `llm_generation`), `evals/golden_dataset.jsonl` (30–50 questions), `evals/run_evals.py`.
  - **Learn:** Measuring RAG objectively across `vector_only`, `lexical_only`, and `hybrid_rrf` (`Recall@5`, `MRR`, Faithfulness/Citation Grounding %, p95 latency, est. cost / 1k queries).
  - **Done when:** `evals/run_evals.py` produces a reproducible comparison table.

- [ ] **Step 10: Tests, CI, SQL Tuning & Load Benchmarks**
  - **Build:** `tests/` (unit + integration tests with mocked LLM/embeddings), `.github/workflows/ci.yml` (`ruff` + `pytest`), `Dockerfile`, `loadtests/locustfile.py`, `EXPLAIN ANALYZE` verification, and final `README.md`.
  - **Learn:** Proving index usage in Postgres (HNSW + GIN) and benchmarking uncached vs. Redis-cached throughput (RPS) and p95 latency.
  - **Done when:** `docker compose up` boots cleanly, GitHub Actions CI passes 100% without live API keys, and `README.md` showcases the architecture diagram + eval and load-test tables.

---

## Core Engineering Rules to Remember

1. **Tenant Isolation Everywhere:** Scope every DB query and every Redis key by `tenant_id`. Never fetch a document or job by `id` alone.
2. **Commit Before Enqueue:** Always commit `documents` and `ingestion_jobs` rows to Postgres *before* enqueuing the ARQ job so the worker never races ahead.
3. **Versioned Cache Keys:** Include `cache_version:{tenant_id}` in query cache keys so invalidation is a single `INCR` ($O(1)$).
4. **Generated `tsvector` Column:** Let PostgreSQL maintain `content_tsv` via `GENERATED ALWAYS AS (to_tsvector('english', content)) STORED`.
5. **Dependency Injection for Testability:** Keep external providers (LLM, embeddings, storage, Redis, Langfuse) behind clean interfaces so `pytest` runs fast and offline.
