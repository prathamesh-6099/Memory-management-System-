# Memora — Long-Form AI Memory Management System

> **🏆 Rank 2 — NeuroHack Challenge 2026 (IIT Guwahati × Smallest.ai)**  
> Secured **2nd Place** in the **NeuroHack Challenge 2026** (Machine Learning Conclave), organized by **IITG.ai (IIT Guwahati)** in collaboration with **Smallest.ai**, for building scalable AI systems with long-term memory capabilities beyond traditional context windows ([Verify Certificate](https://verification.givemycertificate.com/v/671648fa-3d39-49ad-839e-32ec3c0fb3d5)).

<details>
<summary>View Certificate of Excellence (NeuroHack Challenge 2026 — Rank 2)</summary>

![NeuroHack Challenge 2026 Rank 2 Certificate](assets/neurohack-2026-certificate.jpg)

</details>

A multi-layer, persistent memory management engine for conversational AI agents that preserves and retrieves user facts, preferences, constraints, instructions, and commitments across 1,000+ conversation turns. Built for AI agent and backend engineers integrating long-term memory into customer service bots, financial/payment assistants, and personal AI assistants without bloating LLM context windows. The system combines a 3-stage extraction pipeline (heuristic sensory filter, regex pattern classifier, and multi-provider LLM fallback) with dual-layer storage (human-editable Markdown core memory, Redis state/indices, and Qdrant vector embeddings), hybrid semantic-plus-recency retrieval ranked by a 5-signal scorer, and periodic background consolidation (decay, merging, and core promotion).

---

## System Architecture & Data Flow

This repository implements an **in-process Python library and CLI/evaluation harness** (`MemorySystem`) rather than an HTTP service or web UI. Host agent applications invoke `MemorySystem.process_turn()` per conversation turn, which runs extraction, deduplication, persistence, hybrid retrieval, and optional consolidation before returning a token-budgeted prompt context string and active-memory telemetry.

```mermaid
flowchart TD
    Caller["Host AI Agent / CLI Script"] -->|"user_message, priority_types"| MS["MemorySystem.process_turn()"]

    subgraph Extraction["3-Stage Extraction Pipeline (MemoryExtractor)"]
        S1["Stage 1: Sensory Filter\n(Length, keywords, question, specificity)"]
        S2["Stage 2: Regex Classifier\n(Personal, constraint, entity, payment patterns)"]
        S3["Stage 3: LLMExtractor Fallback\n(Groq multi-key / OpenAI / Anthropic)"]
        S1 -->|"score >= 0.3"| S2
        S2 -->|"empty & heuristic > 0.5\nor max conf < 0.7"| S3
    end

    MS --> S1

    subgraph Storage["Deduplication & Multi-Layer Storage"]
        Dedup{"Semantic Dedup\n(Qdrant cosine >= 0.92)"}
        Redis[("RedisStore\nHashes mem:*, dedup:*, type:*, recent_memories")]
        Qdrant[("VectorStore (Qdrant)\n384-dim all-MiniLM-L6-v2 vectors")]
        Flat[("FlatFileStore\nCORE / PREFERENCES / INSTRUCTIONS / CONSTRAINTS.md")]
        Dedup -->|"New or is_update"| Redis
        Dedup -->|"New or is_update"| Qdrant
        Dedup -->|"Duplicate & not update"| Boost["RedisStore.boost_confidence()"]
    end

    S2 --> Dedup
    S3 --> Dedup

    subgraph Retrieval["Hybrid Retrieval & 5-Signal Ranking (MemoryRetriever)"]
        B1["Semantic Branch\n(Qdrant search_similar, user_id filter)"]
        B2["Recency Branch\n(Redis zrevrange recent_memories)"]
        B3["Always-On & Priority Types\n(constraint, instruction, priority_types)"]
        Rank["5-Signal Scorer & Filter\n(Semantic + Type + Recency + Freq + Conf,\nfilter superseded, trim to token budget)"]
        B1 --> Rank
        B2 --> Rank
        B3 --> Rank
    end

    MS --> B1
    MS --> B2
    MS --> B3
    Redis --> B2
    Redis --> B3
    Qdrant --> B1

    subgraph Consolidation["Background Consolidation (Every 50 Turns)"]
        CW["ConsolidationWorker"]
        Decay["Decay & Prune\n(age >= 100 turns)"]
        Merge["Semantic Merge\n(cosine >= 0.85)"]
        Promote["Core Promotion\n(conf >= 0.90, mentions >= 3, access >= 5)"]
        CW --> Decay
        CW --> Merge
        CW --> Promote
        Promote --> Flat
    end

    MS -->|"turn % interval == 0"| CW
    Flat -->|"Always-injected core memory"| Out["Return (memory_context, stats)"]
    Rank -->|"Formatted top-K memories + active_memories"| Out
    Out --> Caller
```

### Key Architectural Components

1. **Orchestrator (`MemorySystem`)**: Owns turn state (`turn_number`), coordinates `MemoryExtractor`, `FlatFileStore`, `RedisStore`, optional `EmbeddingService`/`VectorStore`, `MemoryRetriever`, and `ConsolidationWorker`, and exposes active-memory provenance (`memory_id`, `origin_turn`, `last_used_turn`, `confidence`, `mention_count`, `access_count`) in `stats['active_memories']`.
2. **Core Memory (`FlatFileStore`)**: Reads and updates per-user Markdown files (`CORE.md`, `PREFERENCES.md`, `INSTRUCTIONS.md`, `CONSTRAINTS.md`) under `memory/<user_id>/`. Content from non-empty files is injected on every turn under `### CORE MEMORY (Always Active)`.
3. **Structured State & Indices (`RedisStore`)**: Stores full memory records as Redis hashes (`mem:<memory_id>`), maintains key-based deduplication (`dedup:<type>:<key>`), type sets (`type:<type>`), and a timestamp-ordered sorted set (`recent_memories`), configured with AOF (`appendfsync everysec`) and RDB snapshots in `redis.conf`.
4. **Vector Index (`EmbeddingService` + `VectorStore`)**: Generates 384-dimensional local embeddings via `sentence-transformers` (`all-MiniLM-L6-v2`) and stores them in a Qdrant cosine collection (`memory_vectors`) with deterministic 64-bit MD5-derived point IDs and `memory_type` / `user_id` payload filtering.
5. **Hybrid Retrieval (`MemoryRetriever`)**: Combines vector similarity results, unfiltered recent memories (Phase 5–6 `HYBRID_RETRIEVAL_ENABLED`), and always-on `constraint`/`instruction` records, removes superseded entries, scores candidates with a 5-signal (or 3-signal) weighted sum, enforces `MAX_MEMORIES_TO_RETRIEVE` and `MEMORY_TOKEN_BUDGET`, and increments access counters.
6. **Consolidation (`ConsolidationWorker`)**: Runs periodically (`CONSOLIDATION_INTERVAL_TURNS = 50`) or on demand (`run_consolidation(force=True)`) to decay stale memories, delete memories below `MIN_DECAY_CONFIDENCE`, merge redundant same-type memories, and append high-value memories into Core Memory Markdown files.

---

## Core Features & Technical Capabilities

*Note: There are no HTTP/REST endpoints or frontend UI components in this repository; all capabilities are exposed via the Python `MemorySystem` API and CLI demo/evaluation scripts.*

- **Programmatic Public API (`MemorySystem`)**:
  - `process_turn(user_message, priority_types=None)` — Runs extraction, semantic/key deduplication, storage, hybrid retrieval, prompt formatting, and periodic consolidation; returns `(memory_context, stats)`.
  - `get_prompt_context(user_message, priority_types=None)` — Executes retrieval and prompt composition without extracting/storing new memories.
  - `update_core_memory(file, section, field, value)` — Updates structured fields in a user's Core Memory Markdown file.
  - `run_consolidation(force=False)` / `get_consolidation_stats()` / `is_consolidation_enabled()` — Manual and status interfaces for Phase 4 consolidation.
  - `get_statistics()`, `health_check()`, `clear_memories()` — Diagnostics, store connectivity checks, and reset helpers.
- **3-Stage Memory Extraction (`MemoryExtractor` & `LLMExtractor`)**:
  - **Stage 1 (Sensory Filter)**: Rejects messages `< 5` chars or exact greetings (`hi`, `hello`, `hey`, `thanks`, `ok`, `okay`, `cool`, `nice`) and computes a weighted heuristic score (`length`: 0.30, `keywords`: 0.40, `question`: 0.15, `specificity`: 0.15) against `SENSORY_FILTER_THRESHOLD = 0.3`.
  - **Stage 2 (Pattern Classifier)**: Extracts typed memories (`preference`, `constraint`, `entity`, `commitment`, `instruction`, plus 12 payment/financial regex patterns in `memory-system-phase1-6/src/extractor.py` for account numbers, payment/due amounts, due/deadline dates, payment status, arrangements, and customer/speaker names). Applies `CONFIDENCE_MODIFIERS` (`+0.1` for `always`/`never`/`definitely`/`absolutely`/`must`; `-0.2` for `maybe`/`perhaps`/`possibly`/`might`; `-0.15` for `sometimes`/`occasionally`/`could`).
  - **Stage 3 (LLM Escalation)**: Escalates to `LLMExtractor` (`llama-3.3-70b-versatile` on Groq by default, or OpenAI / Anthropic) with a 3-turn rolling `context_buffer` when Stage 2 yields no results on high-heuristic messages (`> 0.5`) or max confidence `< 0.7`. Merges Stage 2 and Stage 3 outputs by `(type, key)` preferring higher confidence, and filters out memories below `MIN_CONFIDENCE_TO_STORE = 0.6`.
- **Dual-Layer Deduplication & Superseding**:
  - Key-based deduplication in Redis (`dedup:<type>:<key>`) refreshes timestamp recency and boosts confidence.
  - Semantic deduplication via `VectorStore.find_similar_for_dedup()` (`threshold = 0.92`, same `memory_type` and `user_id` in Phase 5–6). Repeated mentions increment `mention_count` and boost confidence (`+0.1` capped at `0.95`); memories flagged `is_update=True` store the new record and link `superseded_by` / `supersedes`.
- **Hybrid Retrieval & Multi-Signal Ranking**:
  - Supports 5-signal weighted ranking: `semantic`, `type` (`TYPE_PRIORITIES`: `constraint=1.0`, `instruction=0.95`, `commitment=0.8`, `preference=0.7`, `entity=0.6`, `fact=0.5`, `event=0.4`), `recency` (`exp(-RECENCY_DECAY_RATE * turns_ago)`), `frequency` (combining `access_count / FREQUENCY_MAX_ACCESSES` and `exp(-FREQUENCY_DECAY_RATE * access_recency)`), and `confidence`.
  - Phase 5–6 (`memory-system-phase1-6/src/config.py`) tunes `RANKING_WEIGHTS_5_SIGNAL` to `{semantic: 0.30, type: 0.40, recency: 0.10, frequency: 0.05, confidence: 0.15}`, reduces `RECENCY_DECAY_RATE` from `0.1` to `0.001`, enables `HYBRID_RETRIEVAL_ENABLED = True` (`RECENCY_RETRIEVAL_LIMIT = 50`, `RECENCY_FALLBACK_SEMANTIC_SCORE = 0.15`), and raises `MAX_MEMORIES_TO_RETRIEVE` to `50` / `MEMORY_TOKEN_BUDGET` to `3000`.
- **Automated Evaluation Suite (`memory-system-phase1-6/evaluation/`)**:
  - `ConversationGenerator` creates synthetic multi-turn conversations and distance-sweep benchmarks (10, 50, 100, 500, 1000 turns).
  - `MemorySystemEvaluator` computes extraction Precision/Recall/F1, RAGAS-style Context Precision/Context Recall/MRR/Top-K, distance-sweep recall, and consolidation metrics.
  - Recorded run in `evaluation/results/evaluation_results.json` reports `89.6%` extraction F1 (on 50 conversations) and `100%` distance-sweep recall at 10, 50, 100, 500, and 1000 turns; `latency_results_1000_turns.txt` records `574.57ms` mean (`1333.14ms` P95) processing and `293.90ms` mean (`378.58ms` P95) retrieval across 1,000 turns.

---

## Tech Stack & Key Design Decisions

| Technology / Library | Role in Project | Why It Fits This Role |
|---|---|---|
| **Python 3.8+** (`MemorySystem`, `src/`) | Core pipeline orchestration, heuristic/regex extraction, ranking, and evaluation | Enables in-process execution with direct bindings to ML embeddings (`sentence-transformers`) and data stores without IPC overhead. |
| **Redis 7** (`redis==5.0.1`, `redis:7-alpine`) | Primary structured store and temporal/type index (`mem:*`, `dedup:*`, `type:*`, `recent_memories`) | Sub-millisecond hash/set/sorted-set lookups with AOF (`appendfsync everysec`) and RDB persistence for durable cross-session state. |
| **Qdrant** (`qdrant-client==1.7.0`, `qdrant/qdrant:v1.7.4`) | Vector store for semantic search and deduplication (`memory_vectors`, cosine distance) | Fast HNSW similarity search with structured payload filtering (`memory_type`, `user_id`) and containerized persistence. |
| **Sentence-Transformers** (`>=3.0.0`, `all-MiniLM-L6-v2`) + **NumPy** (`>=1.21.0`) | Local 384-dimensional embedding generation for memories and queries | Zero API cost, data privacy, and low per-query latency after lazy one-time model load. |
| **Groq SDK** (`>=0.4.0`, `llama-3.3-70b-versatile`) / **OpenAI** (`>=1.0.0`) / **Anthropic** (`>=0.18.0`) | Optional Stage 3 LLM extraction fallback for ambiguous or complex turns | Multi-provider abstraction with Groq as the default low-latency inference backend; called only on escalated turns (~13% in benchmarked payment runs). |
| **Markdown Flat Files** (`FlatFileStore`) | Always-injected Core Memory (`CORE.md`, `PREFERENCES.md`, `INSTRUCTIONS.md`, `CONSTRAINTS.md`) | Human-readable, directly editable, zero-latency storage for high-priority user identity and hard rules. |
| **Docker Compose** | Local orchestration of Redis (`6379`) and Qdrant (`6333` HTTP / `6334` gRPC) | Reproducible single-command backing services with persistent named volumes (`redis_data`, `qdrant_data`). |
| **Evaluation & Plotting Stack** (`ragas`, `datasets`, `langchain`, `scikit-learn`, `pytest`, `matplotlib`, `seaborn`, `pandas`) | Phase 5–6 benchmarking, metrics calculation, and recency-decay visualization | Standardizes retrieval/extraction scoring and visualizes decay/ranking trade-offs across 1,000-turn sweeps. |

---

## Project Directory Structure

```text
.
├── README.md                                        # Root repository documentation (this file)
├── assets/
│   └── neurohack-2026-certificate.jpg               # NeuroHack Challenge 2026 (IITG.ai × Smallest.ai) Rank 2 certificate
└── Memory-management-System-/                       # Primary project repository
    ├── LICENSE                                      # MIT License and third-party license/citation notices
    ├── README.md                                    # Original phase-by-phase repository overview
    ├── Memory-System-phase1-4/                      # Complete runnable Phases 1-4 core package & demos
    │   ├── .env.example                             # Environment variable template (Redis, Qdrant, LLM keys)
    │   ├── Makefile                                 # Targets for install, Docker start/stop/clean, logs
    │   ├── README_Version2.md                       # Phase 1-2 architectural and cost guide
    │   ├── docker-compose.yml                       # Redis 7 Alpine + Qdrant v1.7.4 service definitions
    │   ├── quickstart.sh                            # Automated setup check and Docker startup script
    │   ├── redis.conf                               # Redis AOF persistence and allkeys-lru configuration
    │   ├── requirements.txt                         # Core Python dependencies (redis, qdrant, embeddings, LLMs)
    │   ├── demo_active_memories.py                  # 10-turn active memory tracking & update demo
    │   ├── demo_phase4.py                           # Phase 4 5-signal ranking & manual consolidation demo
    │   ├── example_active_memories.py               # Minimal 5-turn active memory JSON output example
    │   ├── test_customer_conversation.py            # 60-turn payment/customer service conversation test
    │   ├── memory/jennifer_martinez/                # Sample per-user Core Memory Markdown templates
    │   │   ├── CONSTRAINTS.md / CORE.md / INSTRUCTIONS.md / PREFERENCES.md
    │   └── src/                                     # Full Phase 1-4 Python package
    │       ├── __init__.py                          # Package exports and Phase 2 optional import handling
    │       ├── config.py                            # Phase 1-4 thresholds, weights, Redis keys, and env config
    │       ├── consolidation_worker.py              # Phase 4 decay, merging, and core promotion worker
    │       ├── embedding_service.py                 # Lazy-loaded all-MiniLM-L6-v2 embedding & cosine helpers
    │       ├── extractor.py                         # 3-stage extraction pipeline & confidence modifiers
    │       ├── flat_file_store.py                   # Markdown Core Memory reader/updater
    │       ├── llm_extractor.py                     # Stage 3 Groq/OpenAI/Anthropic client & key rotation
    │       ├── memory_system.py                     # Main MemorySystem orchestrator
    │       ├── redis_store.py                       # Redis memory CRUD, dedup/type/recency indices, access tracking
    │       ├── retriever.py                         # Phase 1 fallback & Phase 2-4 multi-signal retriever
    │       └── vector_store.py                      # Qdrant client, collection setup, semantic search & dedup
    └── memory-system-phase1-6/                      # Phase 5-6 hybrid retrieval, evaluation & diagnostics
        ├── ARCHITECTURE.md                          # Detailed architecture, data flow, and latency diagrams
        ├── CHANGELOG.md                             # Version 1.0.0 -> 2.0.0 changelog
        ├── EXECUTIVE_SUMMARY.md                     # Stakeholder summary and ROI/cost breakdown
        ├── QUICK_REFERENCE.md                       # Configuration and usage cheat sheet
        ├── RESULTS_FEBRUARY_2026.md                 # February 2026 optimization and 1000-turn analysis
        ├── requirements_evaluation.txt              # Evaluation, RAGAS, pytest, and plotting dependencies
        ├── run_evaluation.py                        # Full Phase 5 evaluation suite runner (200 samples)
        ├── demo_evaluation.py                       # Quick 10-conversation evaluation demo
        ├── diagnostic_extraction_phases.py          # Phase 1/2/3 pass-rate diagnostic on payment messages
        ├── diagnostic_long_term_recall.py           # Recency decay and 1000-turn recall diagnostic
        ├── analyze_ranking_scores.py / detailed_ranking_analysis.py  # Ranking weight & score inspection scripts
        ├── check_vector_storage.py                  # Redis vs Qdrant storage parity check
        ├── debug_distance_sweep.py / debug_pref_vs_fact.py / debug_semantic_search.py / debug_turn_510.py
        ├── quick_distance_test.py / regenerate_distance_sweep.py / verify_1000_turn.py
        ├── visualize_recency_fix.py                 # Plots old (0.1) vs new (0.001) recency decay curves
        ├── latency_results_1000_turns.txt           # Recorded 1000-turn processing/retrieval latency log
        ├── evaluation/                              # Evaluation framework package
        │   ├── __init__.py / README.md
        │   ├── conversation_generator.py            # Synthetic conversation & distance-sweep generator
        │   ├── evaluator.py                         # Extraction, retrieval, distance-sweep & consolidation evaluator
        │   ├── metrics.py                           # Precision/Recall/F1, RAGAS-style metrics, MRR, decay/merge/promo
        │   ├── fixtures/                            # Pre-generated test_conversations.json & distance_sweep_test.json
        │   └── results/                             # evaluation_results.json & recency_decay_comparison.png
        └── src/                                     # Phase 5-6 updated core modules (overlay on phase1-4/src)
            ├── config.py                            # Hybrid retrieval, gentle decay (0.001), 4th Groq key, 30/40/10/5/15 weights
            ├── extractor.py                         # Adds 12 payment/financial domain regex patterns
            ├── memory_system.py                     # Propagates user_id to memories/retriever; optimizes clear check
            ├── redis_store.py                       # Empty-check optimization in clear_all_memories()
            ├── retriever.py                         # Dual-branch hybrid retrieval + user_id vector filtering
            └── vector_store.py                      # Stores and filters by user_id in Qdrant payloads
```

> **Codebase Layout Note**: `memory-system-phase1-6/src/` contains only the 6 modules modified in Phases 5–6 (`config.py`, `extractor.py`, `memory_system.py`, `redis_store.py`, `retriever.py`, `vector_store.py`). Its modules import `.flat_file_store`, `.embedding_service`, `.llm_extractor`, and `.consolidation_worker` from the same `src` package, which reside in `Memory-System-phase1-4/src/`.

---

## Reliability, Guardrails & Error Handling

- **Graceful Phase 2 & Phase 4 Degradation (`MemorySystem.__init__`)**: `VectorStore`, `EmbeddingService`, and `ConsolidationWorker` are lazy-loaded inside `try/except ImportError` and runtime `try/except Exception` blocks. If `qdrant-client`, `sentence-transformers`, or Qdrant itself is unavailable, `MemorySystem` sets `self._semantic_enabled = False` and falls back to Phase 1 Redis-only retrieval (`MemoryRetriever._retrieve_phase1`).
- **Stage 3 LLM Failure & Rate-Limit Resilience (`LLMExtractor`)**:
  - **Multi-Key Rotation**: `Groq` clients are initialized with `max_retries=0` so `_call_groq()` handles `429` / `rate_limit` / `too many requests` errors directly, rotating `_current_groq_key_index` across all configured `GROQ_API_KEYS` before raising if every key is exhausted.
  - **Schema Validation & Self-Correction Retry**: `_parse_and_validate()` strips markdown code fences, validates that the parsed JSON is a `list` containing `["type", "key", "value", "confidence"]`, clamps `confidence` to `[0.0, 1.0]`, and on `json.JSONDecodeError` issues one corrective retry (`_retry_with_error`) feeding the error and truncated output back to the LLM.
  - **Stage 2 Fallback**: In `MemoryExtractor.extract()`, any uncaught exception from `llm_extractor.extract()` logs an error and falls back to `stage2_memories`.
- **Empty & Noise Input Guards**:
  - `MemoryExtractor.should_extract()` rejects empty/short inputs (`len < 5`) and exact filler greetings before regex or LLM execution.
  - `EmbeddingService.embed_text()` and `embed_texts()` return zero vectors (`[0.0] * 384`) for blank strings instead of failing encoder calls; `compute_similarity()` guards against division by zero when vector norms are `0` and clips cosine scores to `[0, 1]`.
- **Token Budget & Superseding Guardrails (`MemoryRetriever`)**:
  - `_filter_superseded()` strips memories where `superseded_by` is set so outdated facts do not leak after updates or merges.
  - Retrieved sets are capped at `MAX_MEMORIES_TO_RETRIEVE` and trimmed to `MEMORY_TOKEN_BUDGET` (using a `50` tokens/memory estimate).
- **Storage & Health Checks**:
  - `RedisStore.__init__` executes `client.ping()` on startup to fail fast on unreachable Redis, converts `None`/booleans to Redis-safe strings on write and restores Python types on read, and exposes `health_check()` (alongside Qdrant `count()` and flat-file directory existence checks in `MemorySystem.health_check()`).
  - `FlatFileStore` auto-creates `memory/<user_id>/` and touches missing Markdown files on initialization, wrapping file I/O in `try/except`.

---

## Local Setup & Installation

### 1. Prerequisites
- Python 3.8+
- Docker & Docker Compose (for Redis and Qdrant)

### 2. Clone & Start Backing Services (Redis + Qdrant)

```bash
git clone https://github.com/prathamesh-6099/Memory-management-System-.git
cd Memory-management-System-/Memory-System-phase1-4

# Start Redis (port 6379) and Qdrant (ports 6333/6334)
docker-compose up -d
docker-compose ps
```

### 3. Install Python Dependencies

```bash
# Core dependencies (from Memory-System-phase1-4/)
pip install -r requirements.txt

# Note: src/config.py imports `from dotenv import load_dotenv`, which is not listed
# in requirements.txt; install python-dotenv explicitly if not already present:
pip install python-dotenv

# Optional: Phase 5 evaluation & visualization dependencies
pip install -r ../memory-system-phase1-6/requirements_evaluation.txt
```

### 4. Configure Environment Variables

Copy the template and set values in `.env` inside your working project directory (`Memory-System-phase1-4/.env` or `memory-system-phase1-6/.env`):

```bash
cp .env.example .env
```

Exact environment variable names read by `src/config.py`:

| Variable | Default | Purpose |
|---|---|---|
| `REDIS_HOST` | `localhost` | Redis server hostname |
| `REDIS_PORT` | `6379` | Redis server port |
| `REDIS_DB` | `0` | Redis database index |
| `QDRANT_HOST` | `localhost` | Qdrant server hostname |
| `QDRANT_PORT` | `6333` | Qdrant HTTP port |
| `QDRANT_COLLECTION` | `memory_vectors` | Qdrant collection name |
| `LLM_EXTRACTION_MODEL` | `llama-3.3-70b-versatile` | Model identifier for Stage 3 LLM extraction |
| `GROQ_API_KEY` | `None` | Primary Groq API key (when `LLM_PROVIDER = "groq"`) |
| `GROQ_API_KEY_1` | `None` | Optional 2nd Groq API key for 429 rate-limit rotation |
| `GROQ_API_KEY_2` | `None` | Optional 3rd Groq API key for 429 rate-limit rotation |
| `GROQ_API_KEY_3` | `None` | Optional 4th Groq API key (supported in `memory-system-phase1-6/src/config.py`) |
| `OPENAI_API_KEY` | `None` | OpenAI API key (when `LLM_PROVIDER = "openai"` in `src/config.py`) |
| `ANTHROPIC_API_KEY` | `None` | Anthropic API key (when `LLM_PROVIDER = "anthropic"` in `src/config.py`) |
| `LOG_LEVEL` | `INFO` | Logging level string |

*Note: `LLM_PROVIDER` (default `"groq"`) and `STAGE_3_ENABLED` (default `True`) are configured directly in `src/config.py` rather than via `os.getenv`.*

### 5. Run Demos & Evaluation

**Run Phase 1–4 demos (from `Memory-System-phase1-4/`):**

```bash
python example_active_memories.py
python demo_active_memories.py
python demo_phase4.py
python test_customer_conversation.py
```

**Run Phase 5–6 evaluation & diagnostics (from `memory-system-phase1-6/`):**

Because `memory-system-phase1-6/src/` contains only the 6 Phase 5–6 updated files, copy or merge the missing modules (`__init__.py`, `flat_file_store.py`, `embedding_service.py`, `llm_extractor.py`, `consolidation_worker.py`) from `../Memory-System-phase1-4/src/` into `src/` before executing:

```bash
cd ../memory-system-phase1-6
cp -n ../Memory-System-phase1-4/src/{__init__,flat_file_store,embedding_service,llm_extractor,consolidation_worker}.py src/

# Run extraction diagnostics, quick 10-conversation demo, or full 200-conversation evaluation
python diagnostic_extraction_phases.py
python demo_evaluation.py
python run_evaluation.py
```

---

## Future Improvements

1. **Unify Package Layout & Dependency Manifests**: Merge `Memory-System-phase1-4/src/` and `memory-system-phase1-6/src/` into a single installable Python package (`pyproject.toml`), add `python-dotenv` to `requirements.txt` and `requirements_evaluation.txt`, and fix stale script references (such as `demo.py` in `Makefile`/`quickstart.sh` and `process_message` in `diagnostic_long_term_recall.py`).
2. **True Multi-Tenant Redis Key Isolation**: While `memory-system-phase1-6` adds `user_id` filtering to `VectorStore`, `RedisStore` still uses global keys (`mem:<id>`, `dedup:<type>:<key>`, `type:<type>`, `recent_memories`). Namespace all Redis keys and indices by `user_id` (e.g., `user:<user_id>:recent_memories`) so the recency branch, `get_memories_by_type()`, and `clear_all_memories()` remain strictly isolated per user.
3. **Non-Blocking Stage 3 Extraction & API Wrapper**: `MemorySystem.process_turn()` currently executes Stage 3 LLM calls (1.1–3.2s) and periodic `ConsolidationWorker` sweeps synchronously on the request path. Moving extraction/consolidation to an async queue and exposing `MemorySystem` behind a lightweight FastAPI service would decouple turn-response latency from background memory maintenance.
