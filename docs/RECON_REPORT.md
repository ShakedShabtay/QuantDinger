# Phase 0 Read-Only Reconnaissance & Feasibility Audit: QuantDinger US-Equities Swing Platform

**Audit Date:** 2026-12-23  
**Repository:** `OpenByteInc/QuantDinger` (local clone at `/Users/shakedshabtay/dev/QuantDinger`)  
**Audit Mode:** Strictly Read-Only on upstream code (zero upstream source files modified; zero broker connections or credentials configured)  
**Target Use Case:** Single-user, Liquid US Equities (S&P 500 core), Long-only Swing, EOD cadence, IBKR Paper-only through Gate 4, deterministic Risk Charter (0.5%–1.0% risk/trade, max 5 open positions, max 2/sector, 6% monthly drawdown kill switch, mandatory 7-trading-day earnings blackout), baseline strategy `trend_pullback_v1`.

---

## 1. Repo & Git Baseline

### 1.1 Git State, Version & License
- **Current Commit SHA:** `4f0ab0bdacba2744fc4992f32094dfeb0a657cf5` (`git rev-parse HEAD`)
- **Current Branch:** `custom/swing-platform` tracking `origin/custom/swing-platform` (1 commit ahead of `main` at `3a8289f6`)
  - Recent commits (`git log -n 5 --oneline`):
    - `4f0ab0bd` — `chore: scaffold swing extension folder and custom changes log` (already created `extensions/swing_validator/.gitkeep` and `docs/CUSTOM_CHANGES.md`)
    - `3a8289f6` (`origin/main`, `main`) — `Isolate archived option quote tests from live web search (#493)`
    - `0b1ed477` — `Align equity session dates, guard live orders on missing bars and refresh issuer research (#491)`
    - `f35ddff7` — `Bring issuer disclosures and options into research reports and embed PDF fonts (#490)`
    - `f8fc28b0` — `Support multilingual research reports and preserve equity daily history across gaps (#488)`
- **Canonical Application Version:** `5.6.1` (`VERSION:1`)
- **License & Legal Notes:**
  - **License:** Apache License 2.0 (`LICENSE:1-203`; commercial use permitted without fee; modified files must carry change notices per Section 4(b)).
  - **Compliance / Trademarks:** REUSE-compliant (`REUSE.toml`), OpenChain ISO/IEC 5230 & 18974 self-certified (`README.md:721-728`), trademarks retained by Open Byte Inc. (`TRADEMARKS.md`). Desktop (`QuantDinger-Vue`) and Mobile (`QuantDinger-Mobile`) clients are also Apache 2.0, hosted in separate repositories and consumed as prebuilt GHCR images (`README.md:505-510`, `DEVELOPMENT.md:65-79`).

### 1.2 Major Top-Level Directory Map
| Path | Role / Contents |
| --- | --- |
| `backend_api_python/` | Flask API (`app/routes/`), domain services (`app/services/`), data sources (`app/data_sources/`), workers (`app/workers/`, `app/commands/`), Celery (`app/celery_app.py`, `app/tasks/`), SQL migrations (`migrations/`), tests (`tests/`), shared `Dockerfile` |
| `mcp_server/` | Standalone Python MCP server (`quantdinger-mcp` v0.9.2, 80 tools) backed by `/api/agent/v1` |
| `cli/` | Standalone Python CLI (`quantdinger-cli` v0.2.0, entrypoint `qd`) backed by `/api/agent/v1` |
| `docs/` | Architecture, deployment, trading guides, OpenAPI specs (`docs/agent/agent-openapi.json`), and `docs/CUSTOM_CHANGES.md` |
| `extensions/swing_validator/` | Custom extension directory (pre-scaffolded in commit `4f0ab0bd` with `.gitkeep`) |
| `library/` | Community-maintained indicators and 205 Strategy API V2 Python strategy files (`library/strategies/`) |
| `deploy/` | Compose first-start helper (`deploy/compose-first-start.yml`) and AWS Marketplace assets |
| `ops/` | Prometheus, Grafana, and Alertmanager configs for the optional observability overlay |
| `scripts/` | Bootstrap (`bootstrap_env.py`), env sync (`sync_env.py`), doc/version/mojibake checks |
| `docker-compose*.yml` | 6 Compose files (`yml`, `ghcr.yml`, `production.yml`, `observability.yml`, `build.yml`, `research.yml`) |
| `QuantDinger.app/` & `QuantDinger-*.command/.bat` | Desktop launcher wrappers for macOS/Windows |

### 1.3 Required vs. Observed Local Tool Versions
| Tool | Required by Repo | Observed on Local Host | Evidence |
| --- | --- | --- | --- |
| **Python** | `3.12` in Docker (`python:3.12-slim-trixie`, `ruff target-version = "py312"`); `>=3.10` for local backend, `mcp_server`, and `cli` | `Python 3.13.0` | `backend_api_python/Dockerfile:3`, `backend_api_python/pyproject.toml:2`, `DEVELOPMENT.md:7`, `mcp_server/pyproject.toml:9`, `cli/pyproject.toml:9` |
| **Node.js** | `22 LTS` (`node:22.23.4-alpine3.24`) — **only** if building external Vue/Mobile repos from source | `v26.13.1` | `DEVELOPMENT.md:8`, `docker-compose.build.yml:24,35` |
| **Docker & Compose** | Docker `20+` with Compose v2 (`docker compose`) | `Docker 29.10.1` (`/usr/local/bin/docker`); `docker compose` subcommand **not available**; standalone `docker-compose` `v5.8.1` at `/usr/local/bin/docker-compose` | `DEVELOPMENT.md:6`, `README.md:107`, observed `docker --version` / `docker-compose --version` |
| **Local Host Hardware** | — | **16 GiB RAM** (`hw.memsize=17179869184`), **8 CPU cores** (`hw.ncpu=8`), macOS | Observed `sysctl -n hw.memsize hw.ncpu` |

---

## 2. Local Runtime & Resource Footprint

### 2.1 Docker Compose Service Inventory
QuantDinger ships 6 Compose files: `docker-compose.yml` (core source build, **24 services: 23 active by default + 1 profile-gated `mcp`**), `docker-compose.ghcr.yml` (prebuilt GHCR equivalent of 23 services without `mcp`), `docker-compose.production.yml` (hardened limits/read-only overlay), `docker-compose.observability.yml` (+6 monitoring services), `docker-compose.build.yml` (local Vue/Mobile build overlay), and `docker-compose.research.yml` (legacy research key override).

#### Base Stack (`docker-compose.yml:130-898` + `docker-compose.production.yml:1-59`)

| Service | Lines (`docker-compose.yml`) | Published Host Port(s) | Persistent / Shared Volumes | Configured Limits / Budgets | Est. Idle / Working RAM | Required for Lean EOD Swing? |
| --- | --- | --- | --- | --- | --- | --- |
| `env-sync` | L130-141 | None | `./:/workspace`, `first_start` | One-shot init (`restart: "no"`) | ~30 MiB (exits) | Optional (bootstrap only) |
| `postgres` | L146-178 | `127.0.0.1:5432->5432` | `postgres_data`, `init.sql` | `shared_buffers=256MB`, `max_connections=150` | ~150–400 MiB | **Yes** (durable truth) |
| `redis` | L183-203 | `127.0.0.1:6379->6379` | None (ephemeral LRU) | `--maxmemory 128mb` (`allkeys-lru`) | ~20–130 MiB | **Yes** (cache; or `CACHE_ENABLED=false`) |
| `redis-jobs` | L205-225 | None (internal) | `celery_redis_data` (AOF) | `--maxmemory 512mb` (`noeviction`) | ~30–512 MiB | **Yes** (if using Celery backtest/jobs) |
| `kafka` | L227-261 | `127.0.0.1:29092->29092` | `kafka_data` | `KAFKA_HEAP_OPTS=-Xms256m -Xmx768m` | ~450–1,100 MiB | **No** (disableable) |
| `kafka-init` | L263-285 | None | `./.env` | One-shot init (`restart: "no"`) | ~60 MiB (exits) | **No** (tied to Kafka) |
| `migration` | L287-308 | None | `backend_logs`, `backend_data`, `./.env` | Prod overlay: `512m` / `1.0 CPU` (exits) | ~80 MiB (exits) | **Yes** (one-shot) |
| `backend` | L313-408 | `127.0.0.1:5000->5000` | `research_token:ro`, `backend_logs`, `backend_data`, `./.env` | Prod: `2g` / `2.0 CPU`; 2 Gunicorn workers × 4 threads; caches 128+256 MiB | ~350–1,000 MiB | **Yes** |
| `mcp` *(profile: `mcp`)* | L415-439 | `127.0.0.1:7800->7800` | None | Disabled unless `--profile mcp` | ~60–120 MiB | Optional |
| `chart-stream` | L441-467 | None (internal `:5010`) | None | `nofile=65535`, `PUBLIC_STREAM_CONNECTIONS=12000` | ~80–150 MiB | **No** (realtime chart WS) |
| `trading-worker` | L469-503 | None | `backend_logs`, `backend_data`, `./.env` | Prod: `2g` / `2.0 CPU`; DB pool 4–32 | ~250–600 MiB | **Yes** (if live/paper runtime) |
| `kafka-audit-worker` | L505-538 | None | `backend_logs`, `./.env` | Unbounded in prod overlay | ~150–250 MiB | **No** (tied to Kafka) |
| `strategy-dispatcher-worker` | L540-573 | None | `backend_logs`, `./.env` | Unbounded in prod overlay | ~150–250 MiB | **No** (tied to Kafka) |
| `strategy-evaluator-worker` | L575-608 | None | `backend_logs`, `./.env` | Unbounded in prod overlay; DB pool 2–16 | ~200–500 MiB | **No** (tied to Kafka) |
| `scheduler-worker` | L610-639 | None | `backend_logs`, `backend_data`, `./.env` | Prod: `1g` / `1.0 CPU` | ~180–350 MiB | Optional (alerts/schedules) |
| `celery-worker` | L641-678 | None | `research_token:ro`, `backend_logs`, `backend_data`, `./.env` | Prod: `2g` / `2.0 CPU`; concurrency 2 (`ai,maintenance`) | ~300–700 MiB | Optional (AI/maintenance) |
| `celery-backtest-worker` | L680-715 | None | `backend_logs`, `backend_data`, `./.env` | Prod: `3g` / `2.0 CPU`; `--max-tasks-per-child=1`, `--max-memory-per-child=1572864` (1.5 GiB) | ~250–1,600 MiB | **Yes** (if running QD backtests) |
| `celery-beat` | L717-743 | None | `backend_logs`, `backend_data`, `./.env` | Prod: `512m` / `0.5 CPU` | ~120–200 MiB | Optional |
| `frontend` | L757-781 | `127.0.0.1:8888->80` | None | GHCR Nginx SPA (`pull_policy: always`) | ~20–50 MiB | Optional (web UI) |
| `mobile` | L789-806 | `127.0.0.1:8889->80` | None | GHCR Nginx SPA (`pull_policy: always`) | ~20–50 MiB | **No** |
| `research-init` | L809-819 | None (`network_mode: none`) | `research_token`, `research_reader`, `research_writer` | `64m` / `0.25 CPU` (exits) | ~30 MiB (exits) | **No** |
| `research-db` | L821-841 | None (internal) | `research_db`, `research_writer:ro` | `512m` / `0.5 CPU` (2nd PostgreSQL 18!) | ~120–350 MiB | **No** |
| `research-api` | L843-850 | None (internal `:8080`) | `research_reader:ro`, `research_token:ro` | `768m` / `0.5 CPU`, 4 Gunicorn threads | ~180–400 MiB | **No** |
| `research-collector` | L852-866 | None (egress) | `research_reader:ro`, `research_writer:ro` | `768m` / `0.5 CPU` | ~180–450 MiB | **No** |

**Optional Observability Overlay (`docker-compose.observability.yml:12-118`):** Adds 6 more services — `prometheus` (`127.0.0.1:9090`), `alertmanager` (`127.0.0.1:9093`), `grafana` (`127.0.0.1:3000`), `postgres-exporter`, `redis-cache-exporter`, `redis-jobs-exporter` (+ ~0.5–1.5 GiB RAM).

**Total Estimated Footprint:**
- **Default `docker-compose.yml` (23 active containers, 19 steady-state daemons):** ~3.3–4.5 GiB idle RAM, spiking to **8–13+ GiB** under backtest/JVM/worker load (configured ceilings sum to >14 GiB).
- **Pruned Lean EOD Swing Profile (8 steady-state containers):** `postgres`, `redis`, `redis-jobs`, `backend` (1 Gunicorn worker), `trading-worker`, `celery-backtest-worker`, plus optional `frontend` & `scheduler-worker` -> ~1.5–2.2 GiB idle RAM, ~3.5–4.5 GiB peak during backtest.

### 2.2 Disabling Optional Heavy Services (Code-Verified)
1. **Kafka + Distributed Evaluator Stack (saves 5 containers & ~1.2–2.2 GiB RAM):**
   - `backend_api_python/app/workers/trading.py:58-60, 337-365`: Setting `STRATEGY_DISTRIBUTED_BAR_ENABLED=false` bypasses `StrategyEventSubscriptionPlanner` / Kafka and runs Strategy V2 runtimes locally inside `trading-worker` (`self.executor.start_strategy(strategy_id)`).
   - `backend_api_python/app/events/kafka.py:290-296`: Setting `KAFKA_EVENT_PUBLISH_ENABLED=false` returns `InMemoryEventBus()` directly without instantiating Kafka producers.
   - `docker-compose.yml:323-332, 476-483, 616-623, 648-657, 687-696`: Neither `backend`, `trading-worker`, `scheduler-worker`, nor `celery-*` declares `depends_on: kafka`. Only `kafka-init`, `kafka-audit-worker`, `strategy-dispatcher-worker`, and `strategy-evaluator-worker` depend on `kafka`.
2. **Equity Research Subsystem (saves 4 containers including a second PostgreSQL 18 instance & ~0.5–2.1 GiB RAM):**
   - `backend_api_python/app/research/equity_client.py:16-22, 29-32`: Setting `RESEARCH_ENABLED=false` causes `enabled()` to return `False` and `read()` to short-circuit with `{"status": "disabled"}`. `backend` and `celery-worker` do not declare `depends_on: research-api`.
3. **Redis Separation Constraint (DO NOT MERGE):**
   - `docs/architecture/PROCESS_ROLES_AND_TASKS.md:72-73` and `docker-compose.yml:192, 214`: `redis` uses `allkeys-lru` eviction while `redis-jobs` uses `appendonly yes` + `noeviction`. Merging Celery onto evictable cache Redis violates architecture invariants.
4. **Frontend / Mobile / Chart Stream:**
   - `mobile` and `chart-stream` are completely optional for EOD Swing. `frontend` is optional if driving via CLI/MCP/API.

### 2.3 Local Host Constraints & `docker compose up` Execution Notes
- **Compose CLI mismatch:** `docker compose` (v2 plugin) returned `docker compose: not available`; standalone `docker-compose` `v5.8.1` is installed (`/usr/local/bin/docker-compose`). Running `docker-compose -f docker-compose.yml config --quiet` exited `0` (valid YAML, with sandbox warning `open /Users/shakedshabtay/.docker/config.json: operation not permitted`).
- **Missing `.env`:** No `.env` file exists in repo root (`ls -la .env` -> absent). Bootstrapping requires `python scripts/bootstrap_env.py` or `env-sync` first-start before containers can start (`docker-compose.yml:13-14`: backend refuses to start with default `SECRET_KEY`).
- **Live `docker compose up`, idle RAM/CPU measurement, and restart survival check:** **`UNVERIFIED`** in this Phase 0 read-only audit — Docker daemon socket `/var/run/docker.sock` returned `permission denied` in the sandboxed environment, and Phase 0 strict read-only rules preclude generating `.env` or launching/mutating host containers.
- **Critical macOS Native-Run Constraint (No Docker = No Strategy V2 Execution):**
  - `backend_api_python/app/utils/safe_exec_worker.py:78-81, 178-181, 267-269` enforces fail-closed Linux `seccomp` and `Landlock` syscalls (`if not sys.platform.startswith("linux"): raise RuntimeError("sandbox filesystem/network isolation requires Linux")`) with **no in-process fallback** (`docs/architecture/PROCESS_ROLES_AND_TASKS.md:44-45`, `docs/trading/STRATEGY_DEV_GUIDE.md:1076-1080`). Strategy API V2 discovery, backtests, and live callbacks **cannot run natively on macOS Python** — they require a Linux kernel (Docker Desktop VM).
- **16 GiB Host Memory Risk:** With 16 GiB total macOS RAM (`hw.memsize=17179869184`), Docker Desktop's default VM allocation (typically 4–8 GiB) will experience heavy swap or OOM kills if the full 23-container default stack is booted without pruning Kafka and `research-*`.

---

## 3. JEV / Pre-Trade AI Gate (P0 Target)

### 3.1 Exact Implementing Files
- **Core filter service:** `backend_api_python/app/services/ai_decision_filter.py:1-674` (docstring at `:1` literally states: `"""Fail-open AI decision filter for live entry orders."""`)
- **Point-in-time context builder:** `backend_api_python/app/services/ai_decision_context.py:1-442`
- **LLM fallback client:** `backend_api_python/app/services/llm.py:334-342, 1307-1575`
- **Runtime gateway caller & cycle latch:** `backend_api_python/app/services/strategy_v2/live_execution.py:42-44, 72-125, 203-325`
- **Trading executor wiring:** `backend_api_python/app/services/trading_executor.py:1672-1678, 1762-1768, 2225, 2285-2324`
- **Deployment toggle & audit route:** `backend_api_python/app/services/strategy_v2/deployment.py:344`, `backend_api_python/app/routes/strategy_ai_decision_routes.py:1-26` (`GET /api/strategies/ai-decisions`)
- **Env/settings & DB schema:** `.env.example:319-329`, `backend_api_python/app/services/settings/schema/ai.py:10-63`, `backend_api_python/migrations/20260919_ai_decision_filter.sql:1-29`, `backend_api_python/migrations/init.sql:3223-3251` (`qd_ai_decisions`), `backend_api_python/migrations/init.sql:2740-2770` (`strategy_order_intents`)
- **Safety documentation & tests:** `docs/trading/LIVE_TRADING_SAFETY.md:232-235` (explicitly documents fail-open), `backend_api_python/tests/test_ai_decision_filter.py:455-498` (explicitly tests fail-open)

### 3.2 Failure-Mode Audit (Confirmed FAIL-OPEN)
When `ai_decision_filter=True` on a live strategy, `StrategyV2OrderGateway.submit()` (`live_execution.py:281-320`) calls `AIDecisionFilter.evaluate()`. `AIDecisionFilter._evaluate()` (`ai_decision_filter.py:141-231`) tries JEV (`POST {JEV_BASE_URL}/systemone`, `:244-256`) then falls back to `LLMService.call_llm_api()` (`:346-365`).

| Failure Scenario | Observed Behavior & Exact Citations | Current Mode |
| --- | --- | --- |
| **HTTP timeout / network error** | `requests.post(..., timeout=timeout)` (`ai_decision_filter.py:244-256`) raises; caught at `:195-197` (`"Jev decision failed open"`). LLM fallback raises `LLMAPIError`, caught at `:215-217` (`"LLM decision failed open"`). Returns `allowed=True, decision="error_allowed", provider="none", reason="ai_provider_unavailable"` at **`:219-231`**. | **FAIL-OPEN** |
| **Non-200 HTTP status** | `response.raise_for_status()` (`:257`) raises `HTTPError` -> caught `:195-197` -> LLM fallback caught `:215-217` -> returns `allowed=True, decision="error_allowed"` at **`:219-231`**. | **FAIL-OPEN** |
| **Invalid / malformed JSON** | `response.json()` (`:258`) or `_validate_choice_answer()` (`:425-454`) raises; LLM `_json_object()` (`:366, 469-480`) raises -> caught `:195-197` / `:215-217` -> returns `allowed=True, decision="error_allowed"` at **`:219-231`**. | **FAIL-OPEN** |
| **Missing API key / unconfigured** | `if not jev_enabled or not jev_config["api_key"]` (`:164`) -> checks `llm.is_configured()` (`:165-170`) -> if unconfigured, early return `allowed=True, decision="skipped", reason="ai_not_configured"` at **`:171-183`** (or `:219-231` if JEV failed and LLM unconfigured). | **FAIL-OPEN** |
| **Ambiguous / missing decision field** | Missing JEV answers or confidence `< min_confidence` (`:278-286`) raises `ValueError`; invalid LLM `decision not in {"pass","reject"}` (`:367-369`) raises `ValueError` -> caught `:195-197` / `:215-217` -> returns `allowed=True` at **`:219-231`**. **Subtle semantic fail-open (`:299-303`)**: if JEV answers `"insufficient"` with confidence `>= min_confidence`, `allowed` evaluates to `True` (`decision="pass"`). | **FAIL-OPEN** |
| **Uncaught exception outside provider `try` blocks** | Exceptions inside `billing_actor` (`:137-138`), `_jev_config()`, or `build_strategy_decision_context()` (`trading_executor.py:2288-2296`) have no `try/except` in `submit()` (`live_execution.py:281-320`). They propagate to `_run_strategy_loop` (`trading_executor.py:1902-1920`), **stopping the entire strategy** (`_mark_stopped`) rather than cleanly vetoing only the entry. | **CRASH / STRATEGY STOP** (halts exit monitoring!) |

### 3.3 Exit, Stop-Loss, Take-Profit & Emergency Bypass Verification
- **Functional bypass:** **CONFIRMED.** No exit, SL, TP, trailing stop, equity stop, or kill switch triggers an HTTP call to JEV/LLM.
  - Strategy V2 closes/reduces/SL/TP/equity stops emit `close_long`, `close_short`, `reduce_long`, `reduce_short` (`trading_executor.py:1374-1479, 3218-3236`). Inside `AIDecisionFilter._evaluate()`, `ENTRY_ACTIONS = {"open_long", "open_short", "add_long", "add_short", "buy", "sell"}` (`ai_decision_filter.py:21`) causes non-entries to return `allowed=True, decision="skipped", reason="exit_orders_are_not_filtered"` at `ai_decision_filter.py:148-151`.
  - `user_stop_and_close` (`trading_executor.py:676-693`) omits `ai_decision_filter` (defaults `False` at `live_execution.py:42`), bypassing `live_execution.py:281` entirely.
  - Emergency kill switch (`routes/agent_v1/quick_trade.py:532-626`) bypasses `StrategyV2OrderGateway` and `AIDecisionFilter` completely.
- **Two Exit-Path Hygiene Leaks Found:**
  1. `trading_executor.py:2225, 2288-2296`: `_execute_signal()` eagerly executes `build_strategy_decision_context()` (DB queries + Kline/cache reads + indicator math) **even for `close_*` / `reduce_*` exits**. An exception or latency spike in context building can delay or abort an urgent exit.
  2. `live_execution.py:214-219, 281-308`: `submit()` does not gate on `request.action in ENTRY_ACTIONS`, so exits still enter `AIDecisionFilter.evaluate()` (including `billing_actor` and `_persist()`).
  3. Latent hazard at `ai_decision_filter.py:21`: `"sell"` is in `ENTRY_ACTIONS` (harmless for Strategy V2 which uses `open_*`/`close_*`, but hazardous for any direct spot caller using `"sell"` to exit).

### 3.4 Smallest Possible Patch Surface for `FAIL_CLOSED -> VETO_PENDING_HUMAN`
**Zero database schema migrations required:** `"VETO_PENDING_HUMAN"` (18 chars) fits natively into existing `qd_ai_decisions.decision VARCHAR(24)` (`migrations/init.sql:3236`) and `strategy_order_intents.status VARCHAR(32)` (`migrations/init.sql:2751`). Holding vetoed entries in `strategy_order_intents` (never inserting into `pending_orders`) guarantees `PendingOrderWorker` (`pending_orders/claims.py:16, 54`, polling `WHERE status = 'pending'`) can **never** accidentally dispatch them, while preserving full intent payloads for a future human-approval endpoint.

**Exact 3-file patch surface (~40–60 LOC + tests):**
1. **`backend_api_python/app/services/ai_decision_filter.py`**:
   - `:171-183` & `:219-231`: Return `allowed=False, decision="VETO_PENDING_HUMAN"` instead of `allowed=True, decision="skipped"|"error_allowed"` on missing key, timeout, HTTP error, invalid JSON, or provider failure.
   - `:136-139` / `:141-231`: Wrap post-bypass entry evaluation in a defensive `except Exception` returning `allowed=False, decision="VETO_PENDING_HUMAN", reason="ai_filter_exception"` so unexpected errors fail closed without crashing the strategy loop.
   - `:299-303` (recommended): Treat `"insufficient"` on `data_quality` / `risk_check` / `execution_quality` as `allowed=False, decision="VETO_PENDING_HUMAN"`.
2. **`backend_api_python/app/services/strategy_v2/live_execution.py`**:
   - `:214-219, 281-320`: Gate both rejection latch and AI filter on explicit entry actions (`{"open_long", "open_short", "add_long", "add_short"}`) so exits/SL/TP bypass **before** entering `AIDecisionFilter`.
   - `:272`: Block re-submission when `intent.status in {"ai_rejected", "veto_pending_human", "VETO_PENDING_HUMAN"}`.
   - `:285-320`: Wrap `decision_filter.evaluate(...)` in `try/except Exception` failing closed to `VETO_PENDING_HUMAN`; persist `strategy_order_intents.status = 'VETO_PENDING_HUMAN'` when `decision.decision == "VETO_PENDING_HUMAN"` (vs `'ai_rejected'` on deliberate model rejection).
3. **`backend_api_python/app/services/trading_executor.py`**:
   - `:2225, 2288-2296`: Set `ai_decision_filter` only for `live` entry actions (`open_*`/`add_*`) so exits/SL/TP never invoke `build_strategy_decision_context()`.
4. **Tests & Docs:** Update `tests/test_ai_decision_filter.py:455-498`, `tests/test_strategy_v2_order_gateway.py:252-292`, `docs/trading/LIVE_TRADING_SAFETY.md:232-235`.

---

## 4. Strategy API & Research Validation Engine

### 4.1 Strategy API Contract (V2 Only; V1 `NOT_FOUND`)
- **Core files:** `backend_api_python/app/services/strategy_v2/contract.py` (compiler/manifest), `models.py`, `data.py` (`MultiAssetDataPortal`), `protection.py` (`ProtectionEngine`), `runtime.py` (`MultiAssetSimulationBroker` L824-2104, `StrategyV2BacktestRunner` L2107-2750, `StrategyV2LiveSession` L2751-3518), `service.py` (orchestration), `sandbox.py` (process bridge). (Note: `app/services/backtest_engine/` referenced in `README.md` is `NOT_FOUND` on disk; the actual engine lives in `app/services/strategy_v2/`.)
- **Lifecycle Contract (`contract.py:53-59, 360-405`):**
  - Mandatory `initialize(context)` calling `context.set_universe(list | index=... | pool=...)` (`context.params` unavailable in `initialize`).
  - At least one of `handle_data(context, data)`, `on_rebalance(context, panel)`, or a scheduled callback (`run_daily`, `run_weekly`, `run_monthly`). Optional `before_trading_start(context, data)` and `after_trading_end(context, data)` (note: live mode does NOT invoke `after_trading_end`, `STRATEGY_DEV_GUIDE.md:332`).
  - Tunable params declared via `# @param name type default desc range=min:max:step`, read via `context.params.get(...)`.
- **Input OHLCV Schema (`data.py:20, 295-320`, `equity.py:16-22`):** Lowercase `open`, `high`, `low`, `close`, `volume` indexed by unique ascending `DatetimeIndex`, plus optional corporate-action columns (`split_ratio`, `cash_dividend`, `signal_factor`, `split_factor`, `suspended`).
- **Order Signal / Intent Format (`runtime.py:187-203, 675-775`):**
  - Helpers: `order`, `order_value`, `order_target`, `order_target_value`, `order_target_percent`.
  - Supported `order_type`: **`"market"` and `"limit"` ONLY** (`runtime.py:720-726`). **Stop-market / stop-limit entry orders are `NOT_FOUND`** (meaning `trend_pullback_v1` can use next-day open market entries natively, but NOT "stop above signal-day high" entries in Strategy V2).
  - Protection fields: `stop_loss_pct`/`stop_loss_price`, `take_profit_pct`/`take_profit_price`, `trailing_stop_pct`/`points`, `time_limit_seconds` (15 trading days = approximate calendar seconds, not NYSE trading-day count).
- **Sandbox Constraints (`safe_exec.py:19-28, 92-155`, `safe_exec_worker.py:78-269`):** Max 512 KiB source, 13 allowed stdlib/math/pandas/numpy roots, no file/network/DB I/O, **Linux-only seccomp + Landlock** (fails closed on macOS).

### 4.2 Historical US Equity Bar Adjustment & Lookahead Audit
- **US Equity Providers (`data_sources/factory.py:165-166`, `data_sources/us_stock.py:1-1070`):** Primary Yahoo Finance (`v8/finance/chart` + `yfinance`), fallbacks Nasdaq REST (`:748-788`) and Finnhub daily (`:973-1002`). **Polygon, Tiingo (for USStock), Alpaca historical bars, and AkShare (for USStock): `NOT_FOUND`.**
- **CRITICAL SPLIT-BRAIN IN SPLIT/DIVIDEND ADJUSTMENT:**
  1. **Strategy V2 Backtest Engine (`strategy_v2/equity_data.py:48-94, 107-159`, `equity.py:76-116`):** Bypasses `USStockDataSource`, fetches `yfinance.Ticker.history(..., auto_adjust=False, back_adjust=False, actions=True)`, reverses Yahoo split normalization into **raw unadjusted historical prices**, and computes dynamic **point-in-time `signal_factor`** so `get_history()` adjusts past bars as of `current_dt` (no future corporate-action leakage) while fills execute on raw prices with explicit ex-date splits/dividends. **This design is mathematically sound.**
  2. **`USStockDataSource.get_kline()` (`us_stock.py:854-925`, used by live charts & Factor Lab via `strategy_v2/service.py:173, 275, 1120`):** Path 1 (`_fetch_yahoo_chart_once`, `:854-905`) reads `indicators.quote[0]` (**split-adjusted only, NOT dividend-adjusted**). Path 3 fallback (`_fetch_yfinance`, `:907-925`) calls `ticker.history(...)` without `auto_adjust` (modern `yfinance` defaults to **`auto_adjust=True`: split + dividend adjusted**). This produces an inconsistent adjustment basis across fallbacks and non-PIT history in Factor Lab.
- **Bar Event Timing & Lookahead Audit (`runtime.py:2174-2245`):**
  - Clean confirm-on-close -> fill-at-next-open sequence:
    1. `portal.set_clock(t, include_current=False)` (`:2182`) hides bar `t`.
    2. `apply_equity_actions(t)` (`:2183`) processes splits/dividends and cancels stale orders on affected symbols.
    3. Prior bar's `pending_orders` execute at **bar `t` open** (`:2196-2198`); `before_trading_start`/schedules/`on_rebalance` see `<= t-1` and execute at **bar `t` open** (`:2200-2221`).
    4. `process_protections(t)` (`:2226`) evaluates SL/TP/trailing/time-limit against bar `t` OHLC in default `conservative` order: **`stop_loss -> trailing_stop -> time_limit -> take_profit`** (`protection.py:290, 459-460`); gap past trigger fills at `open`, touch fills at trigger price.
    5. `portal.set_clock(t, include_current=True)` (`:2231`) reveals bar `t` close; `handle_data` and `after_trading_end` run and queue orders for **bar `t+1` open** (`:2236-2241`).
- **4 Lookahead / Realism Hazards Identified:**
  1. **Fill-bar volume lookahead:** `_liquidity_cap` (`runtime.py:1133, 1539-1542`) caps bar-open market fills at 10% of the **fill bar's total daily volume**, which is unknown at market open.
  2. **Optimistic limit fills:** Limit orders fill on exact `low <= limit_price` / `high >= limit_price` touch with **zero slippage** (`runtime.py:1209-1242`).
  3. **Unsettled cash dividends:** Because Yahoo actions lack pay dates, `dividend_pay_time` defaults to `0.0` (`equity.py:55`, `runtime.py:926-930`); cash dividends stay permanently in `dividend_receivable` and never enter spendable `available_cash`.
  4. **EOD Live Session Expiry Conflict:** `docs/trading/LIVE_TRADING_SAFETY.md:238-246` states live equity callbacks only evaluate during regular NYSE hours and *"An unsubmitted instruction created outside the current continuous trading segment expires locally; it is not deferred for automatic execution at the next open."* True post-close EOD signal generation -> next-open execution conflicts with this guard.

### 4.3 Validation & Robustness Engine Capabilities (`app/services/strategy_evolution/`)
| Capability | Status | Exact Implementation, Inputs & Limitations |
| --- | --- | --- |
| **Walk-Forward (Anchored / Rolling)** | **PARTIAL / SEVERELY LIMITED** | Multi-fold WFA is **`NOT_FOUND`**. `models.py:100` and `walk_forward.py:143, 189` **hardcode `folds=1`** (`walkForwardMode: "singlePass"` at `service.py:296`). `evaluationMode="segmented"` creates only a single bar-count Train -> Embargo -> Validation -> Embargo -> Blind split (`train_ratio` `[0.40, 0.65]`, `embargo_bars` `[0, 10000]`). **State-bleed bug (`evaluator.py:194-213`):** runs ONE continuous backtest across `train_start..validation_end` and slices the equity curve (`_slice_result`), carrying open positions/cash across the train/embargo/validation boundary. |
| **Blind Holdout** | **SUPPORTED** | Isolated final segment (`blind_ratio` default `0.20`, clamped `[0.0, 0.30]`, min 20 bars), excluded from candidate selection (`engine.py:239-297`, `blindUsedForSelection: False`). |
| **PBO (CSCV)** | **DEGRADED** | CSCV math is implemented in `statistics.py:137-162` (`max_combinations=2000`), **but** `engine.py:257-259, 429-430, 716-720` (`_period_returns`) splits each candidate into **only 4 blocks** (`fourTrainingReturnBlocks`, requires `>= 40` daily returns). $\binom{4}{2} = 6$ combinations quantizes PBO to multiples of `16.67%`, rendering it too coarse as wired. |
| **Deflated Sharpe Ratio (DSR)** | **SUPPORTED** | Implements Bailey & López de Prado (2014) in `statistics.py:104-134` with skew, kurtosis, Euler-Mascheroni $\gamma$, and `trials = len(trials) + 1` (`engine.py:260-264`). |
| **Monte Carlo** | **SUPPORTED** | Circular moving-block bootstrap on daily equity returns (`statistics.py:165-199`; `100..5000` paths, default `1000`; `block_size` `1..60`, auto-capped at $N^{1/3}$). Reports 1/5/25/50/75/95/99 terminal return & max-drawdown percentiles and `lossProbability`. |
| **Slippage / Commission / Stress** | **BASIC (BPS ONLY)** | Fixed proportional percentage `commission` (default `0.0005`) and `slippage` (`0.0005`, market orders only) in `runtime.py:831-834, 1244-1248`. `equity.py:119-135` models HK/CN statutory fees, but for **`USStock` models flat % commission only** (per-share IBKR tiered/fixed pricing, SEC fee, FINRA TAF, and spread/impact = `NOT_FOUND`). Cost stress reruns best candidate across `cost_multipliers` (default `1.0, 1.5, 2.0, 3.0`; `engine.py:640-660`). |

### 4.4 Universe Screening, Earnings Calendar & `extensions/swing_validator/` Integration
- **Multi-Symbol S&P 500 EOD Screening:**
  - Strategy V2 supports up to `1,200` daily symbols (`STRATEGY_V2_MAX_DAILY_SYMBOLS`, `strategy_v2/service.py:55-68`), with built-in PIT `sp500` + 11 US GICS sector pools (`universe.py:403-417, 514-565`) and PIT backfill script (`scripts/backfill_public_universe_history.py:1-581`).
  - **Missing natively:** Standalone EOD screener route/service (`NOT_FOUND`); GICS sector column on Strategy V2 bar frames (`fundamental_data.py:140-175`; `runtime.py:2585` hardcodes `"industry": "Unclassified"`); backtest-level portfolio risk charter (max 5 positions, max 2/sector, 6% monthly drawdown kill switch — `NOT_FOUND`).
- **Earnings Calendar:**
  - **Dedicated Earnings Calendar service, DB table, route, or Strategy V2 helper:** **`NOT_FOUND`**.
  - Only narrow internal reference: `backend_api_python/app/services/fundamental_data.py:801-808` calls `yfinance.Ticker.get_earnings_dates(limit=32)` transiently to lag quarterly fundamentals by `+1 day` (never persisted as an earnings calendar); `market_data_collector.py:1431-1440` reads `ticker.calendar` with a `.empty` check that breaks on modern `yfinance` dicts.
- **Clean Integration via `extensions/swing_validator/` (Zero Core Mutation):**
  - Build `extensions/swing_validator/` as an isolated Python package (runnable natively on macOS without Linux seccomp/Landlock) that imports read-only upstream math where sound (`equity_data.restore_raw_history`, `equity.signal_factors`, `strategy_evolution.statistics.{deflated_sharpe, probability_of_backtest_overfitting, monte_carlo_bootstrap}`) while implementing:
    1. Cached PIT raw-unadjusted S&P 500 EOD OHLCV + GICS sector map (reusing `backfill_public_universe_history.py` / `qd_universe_members`).
    2. Cached PIT Earnings Calendar (`yfinance.get_earnings_dates` + SEC EDGAR / Finnhub fallback) with exact NYSE trading-day distance via `exchange_calendars` (already in `requirements.txt:15`) enforcing the 7-trading-day blackout.
    3. Deterministic EOD Swing Simulator enforcing next-day open (or stop-above-high) fills, `2.0 * ATR(14)` stop loss, `2R` TP / 15-trading-day time exit, max 5 open positions, max 2/sector, 0.5%–1.0% risk sizing, 6% monthly drawdown kill switch, and realistic IBKR US equity commissions/slippage.
    4. Multi-fold Anchored & Rolling Walk-Forward (isolated per-fold state, purged/embargoed) + $S \ge 12\text{–}16$ block CSCV PBO + DSR + Monte Carlo + Blind Holdout.

---

## 5. Interactive Brokers (IBKR) Adapter & Execution Safety

### 5.1 File Inventory & Underlying SDKs
- **IBKR Package:** `backend_api_python/app/services/ibkr_trading/{__init__.py, client.py, session.py, symbols.py, README.md}`, routes `app/routes/ibkr.py:1-439`, auth guard `app/utils/local_brokers.py:1-42` (restricts shared TWS/Gateway to active **`admin` users only**), factory `app/services/live_trading/factory.py:353-357, 387-456`, execution stream `app/services/execution_streams/adapters.py:875-1026` (`IBKRExecutionAdapter`), worker dispatch `app/services/pending_order_worker.py:802-822, 1693-1721, 2438-2620`.
  - **SDK:** **`ib_insync>=0.9.86`** (`backend_api_python/requirements.txt:72`; archived upstream library) over TWS/IB Gateway TCP socket (ports `7496`/`7497`/`4001`/`4002`). **`ib_async`, `ibapi`, and IBKR Client Portal REST API: `NOT_FOUND`.**
- **Alpaca Comparison:** `backend_api_python/app/services/alpaca_trading/{__init__.py, client.py, prepared.py, symbols.py, README.md}`, routes `app/routes/alpaca.py:1-594`, factory `live_trading/factory.py:361-362, 459-515`.
  - **SDK:** **`alpaca-py>=0.44.0`** (`requirements.txt:77`) over stateless HTTPS REST (`paper-api.alpaca.markets` vs `api.alpaca.markets`), explicitly distinguishing `paper` (`PK*`) vs `live` (`AK*`) credentials (`alpaca_trading/client.py:109-138`).

### 5.2 US Equities Native Server-Side Bracket Orders
- **IBKR Adapter (`ibkr_trading/client.py:434-541`):**
  - **YES — native server-side bracket orders are implemented** in `IBKRClient.place_bracket_order()`: creates `LimitOrder` or `MarketOrder` parent (`parent.orderId = getReqId()`, `parent.transmit = False`, `parent.orderRef = client_order_id[:64]`, L473-481), attaches `LimitOrder` TP (`tif="GTC"`, L484-494) and/or `StopOrder` SL (`tif="GTC"`, L495-505) and/or `TRAIL` (limit entries only, L506-511) with `parentId=parent.orderId`, sets `children[-1].transmit = True` (L512), and submits sequentially with `0.05s` sleep (L514-520).
  - **Explicit `ocaGroup` / `ocaType`:** **`NOT_FOUND`** (relies on IBKR's implicit parent-child OCA behavior).
  - **Standalone `place_stop_order` / `place_stop_limit_order` / standalone OCO:** **`NOT_FOUND`** (only `place_market_order`, `place_limit_order`, `place_bracket_order`).
- **Alpaca Comparison (`alpaca_trading/client.py:481-496, 588-600`):**
  - Native `OrderClass.BRACKET` (both TP & SL) and `OrderClass.OTO` (single leg) are implemented for `us_equity` inside `place_market_order` and `place_limit_order`, with nested leg verification (`GetOrderByIdRequest(nested=True)`, L371-380). Standalone OCO, stop entries, and trailing stops: `NOT_FOUND`.
- **Strategy V2 / Worker Default Behavior (`pending_order_worker.py:1059-1127, 2490-2506`, `pending_orders/broker_support.py:61-101`):**
  - By default, Strategy V2 runs **client-side software-monitored SL/TP** via `ProtectionEngine` (`strategy_v2/runtime.py:2795, 3028-3095`), which requires an alive worker + fresh regular-session quotes.
  - Native broker brackets in `_execute_ibkr_order` (`pending_order_worker.py:2490-2506`) are **disabled by default** — gated behind an undocumented opt-in `native_stock_protection=True` flag (`broker_support.py:81-101`, whole shares only, not exposed in deployment/credential API schemas).

### 5.3 CRITICAL PRODUCTION DEFECTS FOUND IN IBKR EXECUTION & RECONCILIATION
1. **CRITICAL BUG — `OwnedSession` breaks `isinstance(client, IBKRClient)` across 5 production paths:**
   - `live_trading/factory.py:354-357, 387, 449` calls `create_ibkr_client(..., shared_session=True)` which returns `prepared_session(config, IBKRClient)` -> an **`OwnedSession`** wrapper (`ibkr_trading/session.py:19-125`).
   - `OwnedSession` does **not** inherit from `IBKRClient` and does not override `__class__`.
   - Therefore `isinstance(client, IBKRClient)` evaluates **`False`** in production at:
     1. `pending_order_worker.py:1701` (`_execute_live_order`) — **live IBKR strategy orders miss `_execute_ibkr_order()` and fall through into the crypto exchange path!**
     2. `pending_order_position_sync.py:990` — **IBKR position sync silently skips the IBKR branch!**
     3. `live_trading/execution.py:294` (`place_order_from_signal`) — raises `LiveTradingError("Unsupported client type: ...OwnedSession")`.
     4. `live_trading/position_query.py:244` — `is_broker` evaluates `False`, misrouting IBKR as crypto spot.
     5. `live_trading/exchange_close_history.py:600` — returns `None`, disabling external flat-close recovery for IBKR.
2. **IBKR Execution Stream Never Auto-Reconnects After TWS/Gateway Disconnect:**
   - `IBKRExecutionAdapter._run()` (`execution_streams/adapters.py:940-952`) exits its thread when `self._client.connected` drops (e.g., daily TWS auto-restart).
   - `ExecutionStreamSupervisor._reconcile()` (`execution_streams/supervisor.py:165-174`) checks `if existing and existing_spec == spec: if not existing.connected: self._run_rest_catchup_limited(spec); continue` and **never respawns a disconnected adapter** until worker restart or config change.
3. **Reconciliation & `clientId` Boundaries:**
   - Durable pre-submit identity (`submission_recovery.py:70-115`), stale claim recovery (`pending_order_worker.py:160, 1233-1234`), PostgreSQL runtime leases + fencing tokens (`workers/trading.py`, `workers/lease_heartbeat.py`, `pending_orders/claims.py:43-127`), and IBKR `reqAllOpenOrders`/`reqCompletedOrders`/`reqExecutions` status sync (`ibkr_trading/client.py:576-655`) are implemented.
   - **Gaps:** No cross-process `clientId` lock or TWS error 326 recovery (`NOT_FOUND`; defaults split into UI=`1`, Orders=`7`, Stream=`8`); `reqCompletedOrders`/`reqExecutions` only cover the active TWS session window (no multi-day Flex Query fallback, `NOT_FOUND`).

### 5.4 Paper-Only + Human Approval Mode Audit
- **Strict IBKR Paper-Only Enforcement (port `7497`/`4002` lock / `DU*` account lock):** **`NOT_FOUND`**.
  - Schema allows any port `1..65535` (`openapi/schemas/high_risk.py:80`, `routes/credentials.py:269, 341`).
  - Worse: `validate_exchange_environment()` (`live_trading/factory.py:142-161`) omits `"ibkr"` from `allowed`, defaulting to `{"live"}` — explicitly setting `environment="paper"` on an IBKR credential raises `LiveTradingError("UNSUPPORTED_TRADING_ENVIRONMENT")`!
  - `asset_overview/sources.py:137-138, 151-152` checks ports `7497`/`4002` and `DU*` prefix strictly for UI labeling, not execution blocking.
  - `LIVE_TRADING_ENABLED=false` (`services/settings/capabilities.py:23`) blocks Strategy V2 `live` deployments and Agent live calls, but **does NOT gate direct `/api/ibkr/order`** (which only checks `@login_required`, `@trading_required`, `@admin_required`).
  - Strategy V2 `execution_mode="signal"` (`pending_orders/signal_execution.py`) runs purely against an internal virtual ledger (`virtual_trading.py`) without connecting to IBKR.
- **Native Human-in-the-Loop / Manual Order Approval Queue:** **`NOT_FOUND`**.
  - `pending_orders` supports only `{"signal", "live"}` (`pending_orders/execution_contract.py:12`); signal rows cannot be promoted to live (`ai_generation_contracts.py:101`).
  - `/api/user/admin-orders/<id>/manual-confirm` (`routes/user.py:2106-2265`) is for USDT membership billing only (`qd_usdt_orders`), not trading orders.
  - MCP `confirm_order=true` / `confirm_live_trading=true` (`mcp_server/src/quantdinger_mcp/server.py:459-490`) are inline boolean parameters on a single HTTP request, not a persisted two-step human approval queue.

---

## 6. MCP / Agent Gateway & Security

### 6.1 Files & Surface Area
- **MCP Server:** `mcp_server/src/quantdinger_mcp/{server.py (L1-1511), tool_contract.py (L1-69), security.py (L1-182)}`. Exposes **80 tools** (`MCP_TOOL_NAMES`, `server.py:32-115`):
  - **55 Read-only tools** (1 public `/health`, 53 `R`, 1 `N` `list_signal_alerts`).
  - **25 Write/Mutating tools** (`tool_contract.py:11-39`): 11 Workspace (`W`), 6 Compute/Backtest/Research jobs (`B`), 5 Signal Alerts (`N`), and **3 Trade/Runtime Control tools (`T`)**: `stop_strategy`, `place_quick_order` (requires `R+T` + `confirm_order=true` + `confirm_live_trading=true` if live), and `emergency_stop_trading`.
  - `POST /api/agent/v1/strategies/<id>/start` (`T`) and all `/admin/*` & `/me/*` token management routes are **intentionally NOT exposed as MCP tools**.
- **Agent Gateway:** `backend_api_python/app/routes/agent_v1/` (18 modules, 91 Flask routes; 86 documented in `docs/agent/agent-openapi.json`, with 5 Human-JWT self-service `/me/tokens*` & `/me/audit` routes in `me_tokens.py` omitted from the OpenAPI spec).
- **Auth & Security Core:** `app/utils/agent_auth.py` (256-bit `qd_agent_` tokens, SHA-256 hashed in `qd_agent_tokens`, scopes `R/W/B/N/C/T`, mandatory `Idempotency-Key` on writes, Redis+memory fixed-window rate limits, `qd_agent_audit` logging), `app/services/agent_token_service.py`, `app/utils/structured_redaction.py`.

### 6.2 Credential Isolation Verification
- **Broker Credentials & Exchange API Keys — ISOLATED (NOT exposed):**
  - `GET /trading/accounts` (`agent_v1/trading_data.py:39-78`) decrypts `encrypted_config` only in memory to compute safe metadata (`exchange_id`, `api_key_hint`, `environment`, `market_scope`, `enable_demo_trading`) and never returns keys/secrets.
  - `GET /strategies/{id}` (`agent_v1/strategies.py:51-62`) runs `redact_strategy_row()` (`agent_v1/_security.py:34-43`).
  - `mcp_server/security.py:redact_secrets()` adds client-side defense-in-depth.
- **LLM API Keys, `.env` Secrets & Admin JWTs — ISOLATED (NOT exposed):**
  - `GET /billing/ai-models` (`agent_v1/capabilities.py:39-50`) exposes only model IDs and rates. No settings/env endpoints exist under `/api/agent/v1`.
  - Human JWTs (`app/utils/auth.py`) and Agent tokens (`agent_auth.py:591-606`) are strictly separated; agents cannot mint/list/revoke tokens.

### 6.3 Security Caveats & Permissive Defaults Found
1. **Permissive Server Defaults (Verified in Code):** Both `LIVE_TRADING_ENABLED` (`app/services/settings/capabilities.py:23`, `.env.example:526`) and `AGENT_LIVE_TRADING_ENABLED` (`app/services/agent_token_service.py:65`, `.env.example:420`), plus `AGENT_GATEWAY_ENABLED` (`capabilities.py:24`), **default to `True`**. Fresh installs must explicitly set `LIVE_TRADING_ENABLED=false` and `AGENT_LIVE_TRADING_ENABLED=false` in `.env` until live execution is approved.
2. **Unbounded Self-Service Notional Caps:** `agent_token_service.py:165-189` enforces no upper ceiling on `max_order_notional` / `max_daily_notional` during `/me/tokens` issuance, and daily caps (`agent_v1/quick_trade.py:148-156`) are tracked per token rather than per tenant.
3. **Hidden Source & Traceback Exposure via Jobs:** `agent_v1/backtests.py:167-189` copies `code` into `qd_agent_jobs.request` without checking `code_hidden`, and `GET /api/agent/v1/jobs/{job_id}` (`agent_jobs.py:181, 534-552`) returns raw `request` and raw `error` tracebacks without `redact_secrets()`.
4. **Inconsistent `markets`/`instruments` Allowlists:** Checked on `markets.py`, `quick_trade.py`, `backtests.py`, `evolution.py`, `research.py`, and `runtime.py:/start`, but **not enforced** on `trading_data.py` (all 7 endpoints), `strategies.py` CRUD, `notifications.py`, or `research_results.py`.
5. **Minor Hygiene:** `qd_agent_tokens.expires_at` (`agent_auth.py:80, 618-620`) compares a UTC-derived naive timestamp against server local time; `SCOPE_C` (`agent_auth.py:42`) is issuable by admins with zero bound routes; `qd_agent_audit` writes fail open on DB error (`agent_auth.py:467-468`).

---

## 7. Executive Recommendation Table

| Audit Dimension | Rating | Evidence-Backed Rationale |
| --- | --- | --- |
| **Runtime Stability & Resource Cost** | **Conditional-Go** | Default Compose launches 23 active containers (~3.3–4.5 GiB idle, 8–13+ GiB peak), risking OOM inside Docker Desktop on this 16 GiB Mac. However, Kafka (5 services) and `research-*` (4 services) cleanly disable via `STRATEGY_DISTRIBUTED_BAR_ENABLED=false`, `KAFKA_EVENT_PUBLISH_ENABLED=false`, and `RESEARCH_ENABLED=false`, cutting to ~8 services (~1.5–2.2 GiB idle). **Hard constraint:** Strategy V2 sandbox requires Linux seccomp/Landlock (cannot run natively on macOS). Live `docker compose up` & restart survival remain `UNVERIFIED` in Phase 0 sandbox. |
| **Research / Validation Integrity** | **Conditional-Go** | Strategy V2's PIT raw-unadjusted equity model (`equity_data.py` + `equity.py`) and next-open fill model (`runtime.py`) are strong foundations, and DSR/MC/CSCV math is reusable. **However, upstream cannot pass institutional Swing validation as-is:** Walk-Forward is hardcoded to `folds=1` with continuous-run train/val state bleed, PBO is degraded to 4 blocks ($\binom{4}{2}=6$), Earnings Calendar is `NOT_FOUND`, GICS sector metadata & monthly DD kill switch are `NOT_FOUND`, stop-entry orders are `NOT_FOUND`, US per-share/regulatory fees are `NOT_FOUND`, and `USStockDataSource` has split-brain adjustment. All research/screening/validation must live in `extensions/swing_validator/`. |
| **P0 Fail-Closed Patch Effort** | **Low** | Confirmed fail-open (`ai_decision_filter.py:171-183, 219-231`), with 2 minor exit-path hygiene leaks. Enforcing `FAIL_CLOSED -> VETO_PENDING_HUMAN` with clean exit bypass requires touching only **3 files (~40–60 LOC)** and **0 DB migrations** (`"VETO_PENDING_HUMAN"` fits `qd_ai_decisions.decision VARCHAR(24)` and `strategy_order_intents.status VARCHAR(32)`). |
| **IBKR US Equities Bracket Support** | **Pivot / High-Risk Conditional** | Although `IBKRClient.place_bracket_order()` implements parent + GTC SL/TP children (`ibkr_trading/client.py:434-541`), **automated IBKR execution in QuantDinger is currently broken/incomplete for our charter:** (1) `OwnedSession` breaks `isinstance(client, IBKRClient)` across 5 core execution/sync paths (`pending_order_worker.py:1701`, `pending_order_position_sync.py:990`, etc.); (2) built on archived `ib_insync` with an execution stream that never reconnects after TWS restart (`supervisor.py:165-174`); (3) broker brackets are disabled by default behind an undocumented whole-share opt-in; (4) strict paper-port enforcement (`7497`/`4002`) is `NOT_FOUND` (and `environment="paper"` throws an error); (5) persisted Human Approval Queue is `NOT_FOUND`; (6) regular-session guard expires off-hours EOD orders locally instead of queueing for next open. |
| **Overall Verdict Recommendation** | **`PIVOT_LEAN_IB_ASYNC`** *(primary)* <br> *(or Conditional `PROCEED_QUANTDINGER` only if Web UI / MCP is a hard requirement)* | **Recommended Path — `PIVOT_LEAN_IB_ASYNC`:** For a single-user, EOD, 5-position US Equities Swing platform on IBKR Paper/Live, QuantDinger imposes heavy multi-container Linux/Docker overhead while requiring us to build the entire S&P 500 EOD screener, 7-day earnings blackout, risk charter, multi-fold WFA, and >4-block PBO externally anyway **AND** perform invasive upstream surgery across 8+ core files to fix IBKR (`OwnedSession`, reconnect, brackets, paper-port lock, human approval queue, EOD session deferral, JEV fail-closed). A lean standalone Python engine (`extensions/swing_validator/` + `ib_async` + SQLite/Postgres + explicit human-approval CLI/webhook + native server-side IBKR brackets with explicit OCA groups) delivers dramatically higher execution safety, lower latency/RAM (<300 MiB native macOS), and zero upstream merge debt.<br><br>**Condition for `PROCEED_QUANTDINGER`:** Only choose `PROCEED_QUANTDINGER` if QuantDinger's prebuilt Web/Mobile UI, multi-user ledger, or 80-tool MCP/Agent Gateway is a non-negotiable product requirement — and budget a mandatory **Phase 1 Upstream Stabilization Sprint** before Gate 1 (1. P0 JEV fail-closed patch; 2. Fix all 5 `OwnedSession` IBKR dispatch bugs + stream auto-reconnect + `native_stock_protection` wiring; 3. Add IBKR paper-port `7497`/`4002` + `DU*` hard guard and persisted `VETO_PENDING_HUMAN`/human-approval queue; 4. Set `LIVE_TRADING_ENABLED=false` & `AGENT_LIVE_TRADING_ENABLED=false` in `.env`; 5. Prune Compose to the 8-service lean profile; 6. Run full validation/screening/earnings in `extensions/swing_validator/`). |
