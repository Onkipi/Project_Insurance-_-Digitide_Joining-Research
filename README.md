A local-first, double-click-to-run Retrieval-Augmented Generation (RAG) platform
implementing the **Bronze → Silver → Gold medallion architecture** with multiple
retrieval strategies, guardrails, evaluation, and an enterprise-style dashboard
UI. Designed to run on a single laptop with no external infrastructure, while
preserving the structural separation a production deployment would have.

```
Raw files ─►  Bronze  ─►  Silver   ─►   Gold    ─►  Retrieval ─►  LLM  ─►  Answer
            (lands)    (cleans +     (indexes)      (router    (with    (with
                       chunks +                     picks      guard-   citations)
                       enriches)                    strategy)  rails)
```

---

## Table of contents

1. [What this is](#what-this-is)
2. [Quick start (no terminal)](#quick-start-no-terminal)
3. [The dashboard UI](#the-dashboard-ui)
4. [Adding your own documents](#adding-your-own-documents)
5. [Architecture deep dive](#architecture-deep-dive)
   - [The medallion pattern](#the-medallion-pattern)
   - [Bronze layer](#bronze-layer)
   - [Silver layer](#silver-layer)
   - [Gold layer](#gold-layer)
   - [Retrieval strategies](#retrieval-strategies)
   - [Adaptive query router](#adaptive-query-router)
   - [LLM client](#llm-client)
   - [Guardrails](#guardrails)
   - [Observability](#observability)
6. [API reference](#api-reference)
7. [Configuration](#configuration)
8. [Project structure](#project-structure)
9. [Development guide](#development-guide)
10. [Testing](#testing)
11. [Deployment](#deployment)
12. [Troubleshooting](#troubleshooting)
13. [Spec → code mapping](#spec--code-mapping)
14. [Limitations & roadmap](#limitations--roadmap)

---

## What this is

This is a **runnable reference implementation** of a modern RAG platform that
mirrors the structural design you'd expect from an enterprise-grade system:

- **Data lake medallion architecture** — raw landings (Bronze), cleaned chunks
  (Silver), and a curated retrieval store (Gold).
- **Adaptive retrieval** — a router picks between naive vector search, hybrid
  (vector + BM25 with reciprocal-rank fusion), and multi-hop retrieval based on
  query shape.
- **LLM abstraction with offline fallback** — uses OpenAI when an API key is
  configured, otherwise falls back to a deterministic mock LLM that builds
  grounded, citation-bearing answers directly from retrieved context.
- **Guardrails** — PII redaction, prompt-injection blocking, grounding floor,
  toxicity heuristic.
- **Observability** — structured JSON logs with trace IDs, in-process metrics
  (counters, histograms with p95).
- **Evaluation harness** — YAML-defined eval set scored against three checks:
  source recall, answer substring match, grounding floor.
- **Dashboard UI** — a single-page web dashboard with sidebar navigation, KPI
  tiles, drag-and-drop folder upload, live activity logs, and pipeline visibility.
- **Sample data bundled** — fake company policies, product specs, and support
  tickets so the platform works out of the box.

It is intentionally **small enough to read end-to-end** (≈3,500 lines of Python
across ~30 modules) but structured the way a real platform would be, so it
scales as you add features.

### What it is not

- Not a Kubernetes operator. The included `kubernetes/` and `infra/` files are
  illustrative scaffolds, not production-ready deployments.
- Not a knowledge-graph implementation. GraphRAG and Cypher are documented in
  the spec but not implemented in this MVP.
- Not multi-tenant. There is no auth layer. Designed for single-machine /
  trusted-LAN use.

---

## Quick start (no terminal)

### macOS

1. **Double-click** [`Start RAG Platform.command`](./Start%20RAG%20Platform.command).
2. A Terminal window opens and runs setup automatically. The first run takes
   about 5 minutes to download Python dependencies (`sentence-transformers`,
   `chromadb`, etc.). Subsequent runs are instant.
3. Your default browser opens to **http://localhost:8000** with the full
   dashboard.
4. To stop, **double-click** [`Stop RAG Platform.command`](./Stop%20RAG%20Platform.command)
   or simply close the Terminal window.

> **First-time Gatekeeper warning:** macOS may say *"`Start RAG Platform.command`
> can't be opened because Apple cannot check it for malicious software."* This
> is the standard warning for any shell script. To fix: **right-click → Open →
> Open**. After once, double-click works forever.

### Windows

1. **Double-click** `Start RAG Platform.bat`. The browser opens to the dashboard.
2. To stop, **double-click** `Stop RAG Platform.bat`.

### Docker

```bash
docker compose up --build
```

Hits `http://localhost:8000/`. The container runs the pipeline on first boot
and then serves the dashboard. Mounts `./data` as a volume so your uploads
survive container restarts.

### Manual CLI (power users)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python -m rag_platform pipeline                  # bronze → silver → gold
python -m rag_platform query "your question"     # one-shot CLI
python -m rag_platform serve                     # start FastAPI on :8000
python -m rag_platform eval                      # run eval harness
pytest tests/                                    # 16 unit tests
```

---

## The dashboard UI

The dashboard is a single-page web app served from `GET /`. All pages refresh
their data every 8 seconds; the **Re-index** button in the top right kicks off
a fresh bronze → silver → gold rebuild in the background. The sidebar groups
ten views under three sections:

### Main

#### Overview

The landing page. Four KPI tiles show **Bronze files** (raw count), **Silver
chunks** (post-clean, post-chunk), **Gold vectors** (cosine-indexed), and
**Queries** (this session). Below, a **Sources by domain** chart breaks down
files by top-level folder (each folder under `data/bronze/` becomes a domain
tag), and a **Recent queries** panel shows the last five questions with the
strategy the router picked. A live **Pipeline state** card shows what the most
recent re-index did (counts) and which step is running if one is in progress.

#### Ask AI

A clean chat UI with five suggested example questions as chips. Submit a
question and each response card shows the **answer with [n] citations**, the
**retrieved source previews** below, and a meta footer with the dispatched
strategy, LLM mode and model, grounding score, citation array, latency, and
trace ID for log correlation.

#### Sources

The **main entry point for uploading your own documents**. A drop zone at the
top accepts:

- Drag-and-drop of **whole folders** (uses `DataTransferItem.webkitGetAsEntry`
  to recursively walk the folder)
- The **Choose folder** button (uses HTML5 `webkitdirectory`)
- The **Choose files** button (multi-file picker)

After upload, the platform **automatically re-indexes** and new chunks become
queryable within a few seconds. A live table below lists every file in Bronze
with its domain, size, chunk count, sha256, and ingestion time.

### Data Pipeline

#### Bronze

The raw-ingestion view. Four stat cards show **Files**, **Domains**, **Total
bytes**, and **Formats** seen. Below, the full manifest table with sha256
checksums, modification times, and ingestion times — the audit trail you need
to trace every chunk back to its source.

#### Silver

A sample of the cleaned chunks: chunk ID, domain, title, auto-extracted
keywords, and a 280-character preview. The total chunk count is shown above
the table.

#### Gold

Index sizes (vectors + keyword entries), the embedding model in use, and the
LLM mode. A live histogram counts how often each retrieval strategy
(naive/hybrid/multi_hop) was dispatched by the router across all queries
since the server started.

### Operations

#### Retrieval

A live log of recent queries (last 50). Each row shows the time, the query, the
strategy chosen with the reason, the source IDs retrieved, the grounding
score, and the latency in ms.

#### Guardrails

Audit log of every query that triggered a guardrail flag: PII redaction,
prompt-injection block, low-grounding warning, etc. Each row shows the time,
the query, the flag pills, and any redactions performed.

#### Evaluation

The offline eval suite. Click **Run eval** to score the platform against the
queries in `evals/test_queries.yaml`. Three checks per query: **Src** (was the
expected source retrieved?), **Sub** (did the answer contain an expected
substring?), **Grd** (did grounding exceed the floor?). Summary header shows
pass rates for all three.

#### Metrics

Every in-process counter and histogram, like a mini Prometheus output.
Histograms display average, p95, and observation count. Useful for spotting
hot paths and slow components.

---

## Adding your own documents

There are three ways to inject documents into the platform:

### 1. Drag a folder onto the dashboard

In the **Sources** tab, drag a folder onto the drop zone. Files are saved
under `data/bronze/uploads/<your-folder>/`, then the pipeline re-indexes
automatically.

### 2. Drop files directly into the bronze folder

Put any supported file under `data/bronze/<some-domain>/`, then click the
**Re-index** button in the top-right of the dashboard. The top-level folder
name becomes the domain tag (visible in the Overview chart).

### 3. CLI re-ingest

```bash
python -m rag_platform pipeline
```

### Supported file types

- `.md`, `.markdown` — markdown documents (first H1 becomes the title)
- `.txt` — plain text
- `.csv` — each row becomes its own chunk (titled by the `subject` or `title`
  column if present)
- `.json`, `.jsonl` — treated as text for now

Unsupported types are silently skipped during ingestion (you'll see them in
`bronze.skipped` log lines). To add OCR for PDFs/images or smarter CSV
handling, see [Development guide / Adding a file type](#adding-a-file-type).

---

## Architecture deep dive

### The medallion pattern

Originally popularised by Databricks, the medallion pattern separates a data
pipeline into three quality tiers:

- **Bronze**: raw arrival. Never modified. The source of truth.
- **Silver**: conformed, cleaned, lightly enriched. The trusted enterprise view.
- **Gold**: curated, denormalised, query-ready. Built for specific consumers.

For RAG, this maps naturally:
- Bronze stores the original documents with provenance.
- Silver chunks them, extracts metadata, normalises format.
- Gold builds the retrieval indexes (vector + keyword) used at query time.

This separation buys you a lot:
- **Reproducibility** — re-derive Silver and Gold any time from Bronze.
- **Auditability** — every chunk traces back to a Bronze file with sha256.
- **Evolution** — swap chunkers, embedders, or chunk sizes without losing data.
- **Quality gates** — each transition between tiers can carry its own
  validations.

### Bronze layer

`src/rag_platform/bronze/ingest.py`

The ingestion job walks `data/bronze/` recursively, ignoring files starting
with `_` or `.`. For each supported file it records:

```json
{
  "source_id": "policies/remote_work.md",
  "absolute_path": "/abs/path/to/file",
  "ext": "md",
  "size_bytes": 1699,
  "modified_at": "2025-01-15T00:00:00Z",
  "ingested_at": "2026-05-26T11:30:00Z",
  "sha256": "e1a27f48f9c4...",
  "domain": "policies"
}
```

These records are written to `data/bronze/_manifest.jsonl`. **No file content
is modified**, only metadata is computed. The manifest is what Silver consumes.

**Domain tag**: the top-level subdirectory under `data/bronze/` is captured as
a "domain" (e.g. `policies`, `specs`, `tickets`). This becomes a filter you can
use at retrieval time and a grouping in the Overview chart.

### Silver layer

`src/rag_platform/silver/`

Silver does three things:

1. **Extract & clean** — `transform.py` has one extractor per file type
   (`_extract_markdown`, `_extract_text`, `_extract_csv`). For markdown it
   pulls the first H1 as the title; for CSV it makes each row a separate
   document.
2. **Chunk** — `chunker.py` splits text into ~400-word chunks (configurable)
   with ~60-word overlap. It prefers paragraph boundaries: it accumulates
   paragraphs until the next would overflow the budget, then emits a chunk
   with the tail of the previous chunk carried forward for overlap. Single
   paragraphs larger than the budget are hard-split.
3. **Enrich** — for each chunk it computes a small keyword list (top tf
   tokens minus stopwords).

Output: `data/silver/chunks.jsonl` where each line is a chunk with `chunk_id`,
`source_id`, `domain`, character offsets, title, keywords, and the text itself.

The chunk_id format is `{source_id}#d{doc_index}#c{chunk_index}` — stable
enough to use as a primary key in the vector store.

### Gold layer

`src/rag_platform/gold/`

Gold maintains two stores in parallel:

- **Vector store** (`vector_store.py`) — ChromaDB persistent collection at
  `data/gold/chroma/`, indexed by cosine similarity. Embeddings are produced
  by `sentence-transformers/all-MiniLM-L6-v2` by default (~80 MB download on
  first run). Chunk text and metadata are stored alongside so we can return
  citations without a join.
- **Keyword store** (`keyword_store.py`) — BM25 index serialised to
  `data/gold/keyword_index.json`. Loaded lazily on first query.

The embedder is wrapped behind `_Embedder` so it can be swapped (e.g. for
OpenAI's `text-embedding-3-small` or any other model) without touching the
rest of the code.

### Retrieval strategies

`src/rag_platform/retrieval/`

Three retrievers are implemented:

#### Naive RAG (`naive.py`)

Standard semantic search: embed the query, return top-k chunks by cosine
similarity. Fastest, sufficient for short focused questions.

#### Hybrid RAG (`hybrid.py`)

Runs vector search and BM25 in parallel, then fuses the results with
**Reciprocal Rank Fusion** (RRF):

```
score(d) = Σ 1 / (k + rank_i(d))     where k = 60 by convention
```

Wins for queries containing **identifiers** (e.g. ticket IDs like `T-1005`),
**error codes**, or specific **quoted phrases** — BM25 nails the exact match
while the vector retriever catches conceptual matches.

#### Multi-hop RAG (`multi_hop.py`)

Two-pass retrieval. Hop 1 uses the original query. Hop 2 extracts high-tf
terms from the top hits that weren't in the original query, appends them, and
re-retrieves. Results are merged and re-ranked. This catches questions where
the answer lives in a document that doesn't share vocabulary with the
question (e.g. *"Compare the remote work policy with the security policy"*).

### Adaptive query router

`src/rag_platform/retrieval/router.py`

Rule-based dispatcher. It inspects the incoming query and picks a strategy:

- **Multi-hop** if the query contains comparison language: *compare, versus,
  difference between, both, also, relate, relationship*.
- **Hybrid** if the query contains an identifier-shaped token (e.g.
  `T-1005`, `RFC-1234`), a multi-digit number, or quoted/code-fenced text.
- **Multi-hop** for long queries (>20 words) with multiple conjunctions —
  these usually need to combine evidence from multiple documents.
- **Naive** otherwise.

This is intentionally rule-based for transparency and zero LLM cost. In
production this would typically be an LLM classifier (e.g. Claude Sonnet)
that picks strategies and may call other tools.

You can also force a strategy via the API:

```bash
curl -X POST localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "...", "force_strategy": "hybrid"}'
```

### LLM client

`src/rag_platform/llm/`

Two implementations behind a single `LLMClient` interface:

- **`OpenAIClient`** — uses the OpenAI chat-completions API. Enabled when
  `OPENAI_API_KEY` is set. Default model `gpt-4o-mini`, configurable via
  `OPENAI_MODEL`.
- **`MockClient`** — a deterministic offline fallback. It takes the
  question's content terms (minus stopwords) and finds the sentences in
  retrieved chunks with the highest term overlap, then stitches them
  together with `[n]` citations. Critically, **the mock produces grounded,
  citable, testable output without needing any external API** — so the
  pipeline, guardrails, and eval harness all run in CI.

Prompts live in `llm/prompts.py` as a single template that includes a strict
"answer only from context" system instruction and a numbered context block.

### Guardrails

`src/rag_platform/guardrails/`

Two filter stages around every query:

#### Input filter (`input_filter.py`)

- **PII redaction**: regex patterns for emails, phone numbers, US SSNs,
  credit cards. Matches are replaced with `<LABEL_REDACTED>` and reported in
  the response's `redactions` list.
- **Prompt-injection blocking**: pattern set matching phrases like *"ignore
  all previous instructions"*, *"disregard the system prompt"*, *"you are now
  a..."*, *"jailbreak"*. Blocked queries return a refusal without retrieval.

#### Output filter (`output_filter.py`)

- **Grounding score**: fraction of the answer's content terms that appear in
  the retrieved chunks. If grounding falls below `min_grounding` (default 0.15),
  the answer is flagged `low_grounding`.
- **Toxicity heuristic**: a tiny banned-token list for demo purposes. Anything
  triggered here blocks the response entirely.
- **Citation extraction**: collects all `[n]` references from the answer so
  the API response includes a structured `citations` array.

This file is the easiest place to plug in a real guardrail system (NVIDIA NeMo
Guardrails, Lakera, the Anthropic API's built-in safety controls, etc.) — just
swap the implementation.

### Observability

`src/rag_platform/observability/`

- **Structured logging** (`logging.py`): every log line is JSON with a
  `trace_id` populated from a context-var. New trace IDs are minted by
  `RAGService.query` so a single request can be traced across retrieval,
  LLM, guardrails, and the API layer.
- **Metrics** (`metrics.py`): an in-process `Metrics` class with counters,
  histograms, and a `timer()` context manager. Snapshots are exposed via
  `GET /metrics` (JSON). In production you would forward these to Prometheus
  via OpenTelemetry.

The dashboard's **Metrics** tab consumes `/metrics` directly.

---

## API reference

### Core RAG endpoints

#### `POST /query`

Ask a question. The router picks a strategy and the pipeline runs end-to-end.

**Request:**
```json
{
  "query": "What is the home office stipend?",
  "top_k": 4,                         // optional, default 4
  "force_strategy": "hybrid"          // optional: naive | hybrid | multi_hop
}
```

**Response:**
```json
{
  "answer": "The home office stipend is $1,200 USD [1].",
  "trace_id": "f725ddc4bb3c",
  "strategy": "naive",
  "strategy_reason": "default vector search",
  "llm_mode": "openai",
  "llm_model": "gpt-4o-mini",
  "grounding_score": 0.62,
  "citations": [1],
  "flags": [],
  "duration_ms": 287.4,
  "redactions": [],
  "hits": [
    {
      "chunk_id": "policies/remote_work.md#d0#c0",
      "source_id": "policies/remote_work.md",
      "title": "Acme Corp Remote Work Policy",
      "score": 0.7321,
      "retriever": "vector",
      "text_preview": "..."
    }
  ],
  "usage": {"prompt_tokens": 612, "completion_tokens": 88, "total_tokens": 700}
}
```

#### `GET /health`

Liveness probe. Returns vector store count, LLM mode, and embedding model.

#### `POST /ingest`

Synchronous re-run of bronze → silver → gold. Used by CI and the Docker
entrypoint. The dashboard uses the background version (`/api/reindex`).

#### `GET /metrics`

JSON snapshot of all in-process metrics (counters and histograms).

### Dashboard endpoints (`/api/*`)

#### `GET /api/overview`

Aggregated stats for the Overview page: pipeline counts, per-domain
breakdown, last 5 queries, last 5 rejections, current reindex state.

#### `GET /api/sources`

List of all files in Bronze with their manifest metadata and chunk counts.

#### `POST /api/upload`

Multipart file upload. Accepts a `files` array and an optional `subfolder`
query parameter. Files are saved under `data/bronze/<subfolder>/`. Unsupported
file types are reported in the `skipped` array.

```bash
curl -X POST 'http://localhost:8000/api/upload?subfolder=my-docs' \
  -F 'files=@document1.md' \
  -F 'files=@document2.txt'
```

#### `POST /api/reindex`

Kick off bronze → silver → gold in a background task. Returns immediately.
Poll `/api/reindex/status` to check progress.

#### `GET /api/reindex/status`

Returns the current step (`idle`, `bronze`, `silver`, `gold`, `done`, `error`),
counts produced so far, and any error.

#### `GET /api/queries/recent?limit=50`

Ring-buffer of recent queries with full results, strategies, sources.

#### `GET /api/guardrails/recent?limit=50`

Ring-buffer of queries that triggered any guardrail flag or PII redaction.

#### `GET /api/silver/sample?limit=30`

Sample of Silver chunks with previews — used by the Silver dashboard view.

#### `GET /api/gold/strategies`

Per-strategy dispatch counts and the full metrics snapshot.

#### `POST /api/eval/run`

Runs the eval harness in the background.

#### `GET /api/eval/last`

Result of the most recent eval run with per-query pass/fail and grounding
scores.

### Auto-generated OpenAPI

Visit **http://localhost:8000/docs** for the interactive Swagger UI, or
**http://localhost:8000/redoc** for ReDoc-style docs. The OpenAPI JSON is
at **http://localhost:8000/openapi.json**.

---

## Configuration

All configuration is via environment variables, optionally loaded from `.env`
at the project root. Copy `.env.example` to `.env` and edit.

| Variable | Default | Description |
|---|---|---|
| `OPENAI_API_KEY` | *(empty)* | If set, use the OpenAI API. Otherwise use the mock LLM. |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI chat model. |
| `EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Embedder. ~80 MB download on first use. |
| `BRONZE_DIR` | `data/bronze` | Where raw files live. |
| `SILVER_DIR` | `data/silver` | Where chunks are written. |
| `GOLD_DIR` | `data/gold` | Where ChromaDB + keyword index live. |
| `TOP_K` | `4` | Default retrieval count. |
| `CHUNK_SIZE` | `400` | Target chunk size in words. |
| `CHUNK_OVERLAP` | `60` | Overlap between adjacent chunks. |
| `API_HOST` | `0.0.0.0` | FastAPI bind address. |
| `API_PORT` | `8000` | FastAPI port. |
| `LOG_LEVEL` | `INFO` | Python logging level. |

Paths can be relative (resolved against the project root) or absolute.

---

## Project structure

```
rag-platform/
├── Start RAG Platform.command          # macOS double-click launcher
├── Stop RAG Platform.command           # macOS shutdown
├── Start RAG Platform.bat              # Windows launcher
├── Stop RAG Platform.bat               # Windows shutdown
├── README.md                           # this file
├── requirements.txt                    # Python dependencies
├── pyproject.toml                      # packaging metadata
├── Dockerfile                          # container image
├── docker-compose.yml                  # one-line Docker bring-up
├── .env.example                        # config template
│
├── data/
│   ├── bronze/                         # raw files (per-domain subfolders)
│   │   ├── policies/                   # bundled sample data
│   │   ├── specs/
│   │   └── tickets/
│   ├── silver/                         # chunks.jsonl (built by pipeline)
│   └── gold/                           # chroma/ + keyword_index.json
│
├── src/rag_platform/
│   ├── __init__.py
│   ├── __main__.py                     # python -m rag_platform
│   ├── cli.py                          # subcommand dispatcher
│   ├── config.py                       # settings + .env loading
│   ├── service.py                      # high-level RAGService.query()
│   ├── activity_log.py                 # in-memory query/rejection ring buffer
│   │
│   ├── bronze/
│   │   ├── __init__.py
│   │   └── ingest.py                   # manifest builder, sha256, provenance
│   │
│   ├── silver/
│   │   ├── __init__.py
│   │   ├── chunker.py                  # paragraph-aware chunking
│   │   └── transform.py                # extractors per file type + enrichment
│   │
│   ├── gold/
│   │   ├── __init__.py
│   │   ├── indexer.py                  # driver: vector + keyword
│   │   ├── vector_store.py             # ChromaDB wrapper + lazy embedder
│   │   └── keyword_store.py            # BM25 index
│   │
│   ├── retrieval/
│   │   ├── __init__.py
│   │   ├── naive.py                    # vector-only
│   │   ├── hybrid.py                   # vector + BM25 with RRF
│   │   ├── multi_hop.py                # two-pass retrieval
│   │   └── router.py                   # adaptive dispatcher
│   │
│   ├── llm/
│   │   ├── __init__.py
│   │   ├── client.py                   # OpenAI + Mock
│   │   └── prompts.py                  # versioned templates
│   │
│   ├── guardrails/
│   │   ├── __init__.py
│   │   ├── input_filter.py             # PII + prompt injection
│   │   └── output_filter.py            # grounding + toxicity + citations
│   │
│   ├── observability/
│   │   ├── __init__.py
│   │   ├── logging.py                  # JSON logger + trace_id context-var
│   │   └── metrics.py                  # in-process counters/histograms
│   │
│   └── api/
│       ├── __init__.py
│       ├── main.py                     # FastAPI app, /query /ingest /health /metrics
│       ├── dashboard.py                # /api/* endpoints
│       ├── schemas.py                  # pydantic request/response models
│       └── ui.py                       # single-page dashboard HTML
│
├── tests/
│   ├── test_chunker.py
│   ├── test_guardrails.py
│   ├── test_router.py
│   └── test_pipeline_e2e.py            # slow; needs sentence-transformers
│
├── evals/
│   ├── test_queries.yaml               # eval set
│   └── run_evals.py                    # offline scorer
│
├── scripts/
│   ├── run_pipeline.py
│   ├── serve.py
│   └── verify_no_embedder.py           # sandbox-only smoke test
│
├── kubernetes/
│   ├── deployment.yaml                 # illustrative K8s manifests
│   └── hpa.yaml                        # HPA on CPU + memory
│
└── infra/
    └── main.tf                         # illustrative Terraform stub (AWS S3)
```

---

## Development guide

### Setting up a dev environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m rag_platform pipeline     # build the initial index
python -m rag_platform serve        # FastAPI with --reload via uvicorn
```

FastAPI's docs at `/docs` are very useful while iterating on the API.

### Adding a new retrieval strategy

1. Create `src/rag_platform/retrieval/your_strategy.py` exporting a function
   that takes `(query, vector_store, top_k, ...)` and returns a list of hit
   dicts in the same shape as the others (`chunk_id`, `text`, `score`,
   `source_id`, etc.).
2. Import it in `retrieval/router.py` and add a branch to `_choose_strategy`
   (heuristic) and `RetrievalRouter.retrieve` (dispatch).
3. Update the `Literal` in `api/schemas.py:QueryRequest.force_strategy` so the
   API accepts the new value.
4. Add a unit test in `tests/test_router.py`.

### Adding a file type

1. Add a `_extract_xxx` function in `src/rag_platform/silver/transform.py`
   that takes a `Path` and yields `(text, meta)` tuples.
2. Register it in the `_EXTRACTORS` dict at the bottom of the file.
3. Add the extension to `SUPPORTED_EXTS` in `src/rag_platform/bronze/ingest.py`
   so the bronze layer will pick it up.
4. Add a sample file under `data/bronze/` and run `python -m rag_platform pipeline`.

For PDFs you'd typically use `pypdf` or `pdfplumber`; for images, `pytesseract`.
The Silver layer is the right place for that work — Bronze stays raw.

### Customising prompts

`src/rag_platform/llm/prompts.py` is the single source of truth. The system
prompt enforces grounded answering and citation; the user message inlines the
context as a numbered list. Both are easy to extend (e.g. add few-shot
examples or a target audience / tone).

### Customising guardrails

To swap in NeMo Guardrails, Lakera, or any other system, replace the body of
`InputFilter.screen` and `OutputFilter.screen`. The `RAGService` only depends
on the return shapes (`InputDecision`, `OutputDecision`), not the
implementation.

---

## Testing

### Unit tests (fast)

```bash
pytest tests/test_chunker.py tests/test_guardrails.py tests/test_router.py
```

Covers the chunker (paragraph boundaries, overlap, hard-splits), guardrails
(PII redaction, prompt-injection block, grounding scoring, citation
extraction), and router heuristics.

### End-to-end smoke test (slow)

```bash
pytest tests/test_pipeline_e2e.py
```

Loads the bundled sample data, builds the full index, and runs two real
queries. Needs `sentence-transformers` (~500 MB of PyTorch).

### Evaluation harness

```bash
python -m rag_platform eval
```

Scores the platform against `evals/test_queries.yaml`. Each query has:

```yaml
- id: remote_work_days
  query: How many days a week can I work from home?
  expected_substrings: ["3 days", "three days"]
  expected_sources: ["policies/remote_work.md"]
  min_grounding: 0.2
```

The runner reports three pass rates: **source recall** (did we retrieve at
least one expected source), **answer match** (did the answer contain at least
one expected substring), **grounding ≥ τ** (did grounding meet the floor).
Source recall is the hardest signal — it tests retrieval quality independent
of LLM behaviour — and exit code is 0 iff source recall ≥ 75%.

### Continuous integration

The platform is designed to be CI-friendly:
- No external API key is required (mock LLM fallback).
- Pipeline is deterministic given the same inputs.
- All test commands work in headless / no-network environments after
  dependencies are pre-installed.

---

## Deployment

### Docker

The included `Dockerfile` builds a single-stage Python image. `docker-compose.yml`
mounts `./data` so uploads persist across restarts:

```bash
docker compose up --build
# in another shell:
curl http://localhost:8000/health
```

To set an OpenAI key, populate `.env`. Docker Compose reads it automatically.

### Kubernetes

`kubernetes/deployment.yaml` provides an illustrative deployment, service, and
PVC. `kubernetes/hpa.yaml` adds horizontal autoscaling on CPU and memory.

```bash
docker build -t rag-platform:0.2.0 .
kubectl apply -f kubernetes/
```

In a real cluster you'd also want:
- Secret management (the OpenAI key is wired up via `secretKeyRef`).
- Network policies isolating the vector store.
- A dedicated GPU node pool for the embedder if you switch to a larger model.

### Terraform

`infra/main.tf` is a minimal AWS scaffold that provisions three S3 buckets
(one per medallion tier) with versioning and SSE. It is intentionally tiny —
extend it with your VPC, EKS cluster, IAM roles, and managed databases as
needed.

```bash
cd infra
terraform init
terraform plan
```

---

## Troubleshooting

### *"`Start RAG Platform.command` can't be opened because Apple cannot check it…"*

Standard macOS Gatekeeper warning for any shell script. Right-click the file →
**Open** → **Open**. Do this once and double-click works forever.

### Browser opens but says "This site can't be reached"

The server may still be starting (especially the first run, when
sentence-transformers downloads model weights). Wait 30 seconds and refresh.
You can also check `.server.log` in the project folder for progress.

### `chromadb.errors.InternalError: disk I/O error`

This happens on some unusual filesystem mounts (FUSE, certain network mounts).
Move the project into your home directory or set `GOLD_DIR` to a path on a
regular local disk.

### Pipeline reports `silver.skip_unsupported`

The file extension isn't in `SUPPORTED_EXTS`. Add it via the
[Adding a file type](#adding-a-file-type) guide, or rename the file.

### Querying returns "I don't have enough information…"

Either:
- The Gold index is empty — click **Re-index** in the dashboard, or run
  `python -m rag_platform pipeline`.
- The relevant chunks weren't retrieved — open the **Retrieval** tab to see
  which sources came back, and try forcing the `hybrid` strategy if your
  question contains an identifier.

### "Address already in use" on port 8000

Either:
- The previous server is still running — double-click `Stop RAG Platform.command`.
- Another process owns 8000 — the launcher will scan 8000–8005 and pick the
  first free one automatically.

### Pip install is very slow

`sentence-transformers` pulls in PyTorch which is large (>500 MB). On slow
connections the first install can take 10+ minutes. After install it's
cached in `.venv/` and subsequent launches are instant.

### Want to remove all uploaded data

```bash
rm -rf data/bronze/uploads data/silver data/gold
python -m rag_platform pipeline    # rebuilds from the bundled samples only
```

---

## Spec → code mapping

The architecture spec describes a much broader system than this MVP
implements. Here's exactly where each layer of the spec lives in the code,
including what was deliberately left out for scope.

| Spec section | Implementation |
|---|---|
| Bronze ingestion (CDC, lineage, provenance) | `src/rag_platform/bronze/ingest.py` — manifest, sha256, immutable raw files. Real CDC requires Kafka/Debezium — not in MVP. |
| Silver cleansing, chunking, enrichment | `src/rag_platform/silver/` — extractors, chunker, keyword enrichment. PII redaction is at the API layer (input filter). |
| Silver OCR for PDFs | Not implemented — see [Adding a file type](#adding-a-file-type). |
| Gold vector store | `src/rag_platform/gold/vector_store.py` — ChromaDB. |
| Gold keyword index | `src/rag_platform/gold/keyword_store.py` — BM25. |
| Gold knowledge graph | Not implemented in MVP — would live alongside `vector_store.py`. |
| Naive RAG | `src/rag_platform/retrieval/naive.py`. |
| Hybrid RAG (RRF fusion) | `src/rag_platform/retrieval/hybrid.py`. |
| Multi-hop RAG | `src/rag_platform/retrieval/multi_hop.py`. |
| Adaptive RAG router | `src/rag_platform/retrieval/router.py` — rule-based, swap in an LLM classifier for production. |
| Graph RAG, Self-RAG, Corrective RAG | Documented in spec but not implemented in MVP. |
| LLM abstraction | `src/rag_platform/llm/client.py` — OpenAI + mock. |
| Prompt versioning | `src/rag_platform/llm/prompts.py` — single source of truth. |
| Multi-LLM routing | Could be added by composing multiple `LLMClient`s in `service.py`. |
| Token optimisation | Top-k pre-rank, no other compression yet. |
| Observability (tracing) | `src/rag_platform/observability/logging.py` — trace IDs via context-var. OpenTelemetry would be a drop-in replacement. |
| Observability (metrics) | `src/rag_platform/observability/metrics.py` — in-process; forward to Prometheus in production. |
| Dashboards (LangSmith/Langfuse) | Built in: `src/rag_platform/api/ui.py` exposes everything. |
| Validation / guardrails | `src/rag_platform/guardrails/` — PII, prompt injection, grounding, toxicity. Swap for NeMo / Lakera in production. |
| Confidence scoring | Implicit via `grounding_score`. Explicit confidence model not implemented. |
| Security & RBAC | Not implemented — single-machine MVP. |
| Encryption | Default to disk encryption at the OS level; vector store encryption-at-rest would need a custom Chroma backend. |
| Infrastructure (IaC, K8s) | `kubernetes/`, `infra/`, `Dockerfile`, `docker-compose.yml` — illustrative scaffolds. |
| Autoscaling | `kubernetes/hpa.yaml` — CPU + memory. |
| GPU orchestration | Not in MVP — the embedder runs on CPU. |
| Eval pipeline | `evals/` — source recall, answer match, grounding floor. |
| Agentic / tool-augmented RAG | Documented in spec but not implemented in MVP. |
| Multi-agent RAG | Documented in spec but not implemented in MVP. |

---

## Limitations & roadmap

### Known limitations

- **Single-user**: no auth, no multi-tenancy, no per-user data segregation.
- **No knowledge graph**: GraphRAG / agentic / multi-agent are spec-only.
- **PII detection is regex-based**: misses unconventional formats. A real
  deployment should use Presidio or a hosted PII service.
- **Mock LLM is extractive**: it picks sentences from context with high
  query-term overlap, but cannot synthesise. Real OpenAI gives much better
  answers — use that for production.
- **ChromaDB embedded mode** doesn't scale beyond ~10M vectors. Switch to
  Qdrant or Milvus for larger corpora.

### Likely next steps

1. **Reranker** (Cohere Rerank or a local cross-encoder) before the LLM call.
2. **Streaming responses** — token-by-token from the LLM into the UI.
3. **PDF + image ingestion** via `pdfplumber` + `pytesseract`.
4. **Multi-tenancy** — tag chunks with a tenant ID and filter at retrieval.
5. **Real reranker-based corrective RAG** — implement the iteration loop.
6. **Production embedder** — swap MiniLM for `text-embedding-3-large` or
   `bge-m3` and benchmark.
7. **Caching** — embedding cache for repeated queries, LLM response cache for
   identical contexts.

---

## License & credits

This is a reference implementation built to demonstrate a complete RAG
architecture in one runnable package. The code is yours to use, adapt, and
extend. The bundled sample data is fictional and only exists to make the
platform demonstrable out of the box.

External components used:

- **FastAPI** + **Uvicorn** — web framework and ASGI server
- **ChromaDB** — embedded vector database
- **sentence-transformers** — open-source embedding models
- **rank-bm25** — pure-Python BM25 implementation
- **pydantic** — request/response validation
- **OpenAI Python SDK** — optional LLM backend

Architecture inspired by:

- The Databricks "medallion" lakehouse pattern
- The NVIDIA RAG Blueprint (microservice topology)
- LangChain's retrieval and prompting abstractions
- RAGAS and LangSmith's evaluation methodology
- NeMo Guardrails' policy-as-data approach
