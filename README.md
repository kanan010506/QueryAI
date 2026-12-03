<div align="center">

# QueryAI

### Ask your database questions in plain English — get verified SQL, real rows, a chart and an explanation.

**Secure, multi-tenant Text-to-SQL analytics platform · Spring Boot 3.5 · Java 21 · React 18 · PostgreSQL + pgvector**

[![CI](https://github.com/warismittal/QueryAI/actions/workflows/ci.yml/badge.svg)](https://github.com/warismittal/QueryAI/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-21-2f5a3b)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-3d6b4a)
![React](https://img.shields.io/badge/React-18-3b5f8a)
![Tests](https://img.shields.io/badge/tests-167%20passing-3d6b4a)
![Deploy](https://img.shields.io/badge/deploy-Render%20%7C%20Docker-9a6a12)

[Live demo](https://queryai-unbn.onrender.com/)

[Overview](#1-overview) · [Pipeline](#3-the-query-pipeline) · [Quick start](#5-quick-start) · [Configuration](#7-configuration-reference) · [Deployment](#8-deployment-runbook) · [Operations](#9-operations--troubleshooting) · [Security](#10-security-model) · [API](#11-api-reference)

</div>

---

## Manual contents

| # | Section | For |
|---|---|---|
| 1 | [Overview](#1-overview) | Everyone |
| 2 | [System architecture](#2-system-architecture) | Engineers, reviewers |
| 3 | [The query pipeline](#3-the-query-pipeline) | Engineers |
| 4 | [Feature catalogue](#4-feature-catalogue) | Product, users |
| 5 | [Quick start](#5-quick-start) | Everyone |
| 6 | [Local development](#6-local-development) | Contributors |
| 7 | [Configuration reference](#7-configuration-reference) | Operators |
| 8 | [Deployment runbook](#8-deployment-runbook) | Operators |
| 9 | [Operations & troubleshooting](#9-operations--troubleshooting) | Operators, support |
| 10 | [Security model](#10-security-model) | Security reviewers |
| 11 | [API reference](#11-api-reference) | Integrators |
| 12 | [Data model](#12-data-model) | Engineers |
| 13 | [Quality: testing & benchmark](#13-quality-testing--benchmark) | Engineers, reviewers |
| 14 | [Codebase map](#14-codebase-map) | Contributors |
| 15 | [Contributing](#15-contributing) | Contributors |
| 16 | [Limitations & roadmap](#16-limitations--roadmap) | Everyone |
| 17 | [Team & acknowledgements](#17-team--acknowledgements) | — |

---

## 1. Overview

Business questions live with managers; the data lives in SQL databases; the bridge is usually an overloaded analyst. QueryAI lets anyone in a workspace ask:

> *“Show the top 10 customers by total spending this year, compare with last year, and flag anyone whose spending fell by more than 15%.”*

and receive, in seconds:

| Output | Guarantee |
|---|---|
| **SQL** | Shown in full, dialect-correct (PostgreSQL / MySQL), validated before it runs |
| **Rows** | Real results from your database — never invented |
| **Chart** | Chosen from the shape of the result (bar, line, pie, scatter, metric) |
| **Explanation** | 2–3 sentences grounded only in the returned rows |
| **Audit trail** | Who asked what, which SQL ran, how long it took |

**Design principle — the LLM is untrusted.** The model writes SQL; it never decides what runs. Every statement passes static analysis, an `EXPLAIN` dry run and a read-only transaction that is always rolled back. Personal data is masked by role before it leaves the server.

### At a glance

| | |
|---|---|
| Backend | Java 21, Spring Boot 3.5 (Web, Security, Data JPA, Validation, Actuator), Spring AI 1.0 |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS 4, TanStack Query, Monaco, Recharts, React Flow, three.js |
| Data | PostgreSQL 16 + pgvector (application DB, 22 tables via Flyway); targets: PostgreSQL & MySQL 8 |
| AI | Any OpenAI-compatible API (Groq, OpenAI, Ollama) or Anthropic; local or neural embeddings |
| Size | ~11.2k lines Java (152 files) · ~8.1k lines TypeScript (57 files) · 90 REST endpoints |
| Quality | 167 automated tests (unit, Testcontainers integration, Vitest) · 40-question accuracy benchmark |
| Delivery | One Docker image (UI + API) · Docker Compose locally · Render blueprint in the cloud |

---

## 2. System architecture

![Architecture](docs/diagrams/architecture.png)

QueryAI is a **modular monolith**: one deployable, internally split into feature packages with strict layering (`Controller → Service → Repository → Entity`).

```mermaid
flowchart LR
  subgraph Client["Browser"]
    UI["React SPA<br/>Studio · Schema · Dashboards · Admin"]
  end
  subgraph Server["Spring Boot 3.5 · Java 21"]
    direction TB
    SEC["security<br/>JWT · rate limits"]
    ORC["analytics<br/>AnalysisOrchestrator"]
    AI["ai<br/>intent · retrieval · generation · interpretation"]
    SQL["sql<br/>lexer · validator · EXPLAIN · read-only executor"]
    DS["datasource<br/>AES-GCM secrets · host guard · Hikari pools"]
    PII["pii<br/>detection · masking"]
    DOM["workspace · savedquery · dashboard<br/>conversations · history · audit · upload"]
  end
  LLM[("LLM provider<br/>Groq / OpenAI / Ollama / Anthropic")]
  APP[("App DB<br/>PostgreSQL + pgvector")]
  TGT[("Your databases<br/>PostgreSQL / MySQL — read-only")]

  UI -- "HTTPS · /api/v1 · Bearer JWT" --> SEC --> ORC
  ORC --> AI --> LLM
  ORC --> SQL --> DS --> TGT
  SQL --> PII
  ORC --> DOM --> APP
```

| Tier | Responsibility | Never does |
|---|---|---|
| Presentation | Rendering, input, charts, token storage | Talk to databases or the LLM directly |
| Application | Auth, permissions, pipeline, validation, masking, audit | Commit anything on a target database |
| Data | App state (users, workspaces, history, embeddings); customer data | Share credentials with the browser |

---

## 3. The query pipeline

`POST /api/v1/analytics/analyze` is handled by `AnalysisOrchestrator`. Every stage is timed and returned to the UI as a trace.

```mermaid
flowchart TD
  A([Question received]) --> B{Role ≥ ANALYST,<br/>grant & AI quota OK?}
  B -- No --> X1[[403 / 429 returned]]
  B -- Yes --> S1["① Intent analysis<br/><sub>metrics · dimensions · filters · time range</sub>"]
  S1 --> S2["② Schema retrieval<br/><sub>lexical rank + pgvector similarity + FK neighbours</sub>"]
  S2 --> S3["③ Glossary<br/><sub>business definitions, e.g. revenue</sub>"]
  S3 --> S4["④ SQL generation<br/><sub>structured JSON output</sub>"]
  S4 --> C{Needs clarification?}
  C -- Yes --> Q[[Ask user a follow-up]]
  C -- No --> S5{"⑤ Validation<br/><sub>static + EXPLAIN</sub>"}
  S5 -- Fail --> R{Repair left?}
  R -- Yes --> RP["Self-repair<br/><sub>errors fed back to the model</sub>"] --> S5
  R -- No --> X2[[Blocked · explained · recorded]]
  S5 -- Pass --> S6["⑥ Read-only execution<br/><sub>timeout · row cap · rollback · PII masking</sub>"]
  S6 --> S7["⑦ Interpretation<br/><sub>grounded in returned rows</sub>"]
  S7 --> S8["⑧ Chart recommendation"]
  S8 --> P[(History · conversation · audit)]
  P --> Z([Answer on screen])
```

| # | Stage | Class | Output |
|---|---|---|---|
| 0 | Authorise | `DataSourceAccess`, `WorkspaceService.ensureAiQuota` | Data source the caller may query |
| 1 | Intent | `IntentAnalysisService` | `IntentAnalysis` (keywords, metrics, filters) |
| 2 | Schema retrieval | `SchemaRetrievalService`, `SchemaRanker`, `SemanticSchemaIndex` | Relevant tables as compact DDL |
| 3 | Glossary | `GlossaryRetrievalService` | Applicable business terms |
| 4 | Generation | `SqlGenerationService`, `PromptTemplates`, `LlmClient` | `{ sql, explanation, needsClarification }` |
| 5 | Validation + repair | `SqlValidationService` → `SqlSafetyValidator`, `SqlLexer` | `VALID` / `WARNING` / `INVALID` + issues |
| 6 | Execution | `SqlService`, `SqlExecutionService`, `TargetConnectionRegistry`, `PiiService` | `QueryResult` (masked) |
| 7 | Interpretation | `ResultInterpretationService` | Plain-language summary (AI or labelled system summary) |
| 8 | Chart | `ChartRecommendationService` | Chart type + axes |
| — | Persist | `QueryRunRepository`, `ConversationService`, `AuditService` | History row, chat turn, audit event |

**Failure semantics.** The orchestrator is intentionally not `@Transactional`: each persistence step commits on its own, so a late failure still leaves an accurate history record. If no model is configured the API returns `503 LLM_NOT_CONFIGURED` and manual SQL keeps working.

<details>
<summary><b>Sequence view</b></summary>

![Sequence](docs/diagrams/sequence.png)

</details>

### 3.1 Seven layers between a query and your data

![SQL validation](docs/diagrams/sql-validation.png)

| Layer | Mechanism | Stops |
|---|---|---|
| 1 | Exactly one statement; must be `SELECT` / `WITH … SELECT` | Stacked queries, DML |
| 2 | Forbidden keywords (`INSERT`, `DROP`, `GRANT`, `COMMIT`, `INTO`, …) via a real lexer | Writes, DDL, transaction control |
| 3 | Forbidden functions (`pg_sleep`, `pg_read_file`, `dblink`, `LOAD_FILE`, `SLEEP`, …) | DoS, file access, exfiltration |
| 4 | System catalogs blocked; table allow-list from the authorised schema | Metadata snooping, hidden tables |
| 5 | `EXPLAIN` dry run with cost ceiling | Unknown columns, runaway joins |
| 6 | `SET TRANSACTION READ ONLY`, query timeout, `maxRows`, unconditional rollback | Anything that slipped through |
| 7 | Read-only Hikari pools + recommended SELECT-only DB user | Defence at the database itself |

---

## 4. Feature catalogue

| Area | Capabilities |
|---|---|
| **AI Query Studio** | Chat with follow-ups and clarifications · pipeline trace · Monaco SQL editor with autocomplete, Validate/Run and named parameters · sortable/filterable results · CSV export · animated charts |
| **Connections** | PostgreSQL & MySQL · step-by-step diagnostics (host policy → DNS → TCP → auth → probe → schema) · per-source row/time limits · restricted sources with explicit grants |
| **Schema explorer** | Tables, columns, keys, indexes, row estimates · interactive ER diagram · editable descriptions · business glossary · semantic search |
| **CSV upload** | RFC 4180 parser · delimiter detection · type inference over every row · lands in a per-workspace warehouse schema · instantly queryable |
| **PII protection** | Automatic column classification (email, phone, name, address, DOB, national ID, card, bank, IP, credentials) · masking below ADMIN, including aliases and expressions · free-text scrubbing · admin “preview as analyst” |
| **Saved queries** | Folders · version history with restore · parameterised templates · private / workspace sharing |
| **Dashboards** | Query-backed widgets · drag & resize · persisted layout · live refresh · permission-aware sharing |
| **Workspaces & admin** | Owner / Admin / Analyst / Viewer · invitations · monthly AI quotas · audit log · platform admin console |
| **Evaluation** | Built-in benchmark runner comparing real result sets, tracked per model |
| **Experience** | Animated three.js landing · themes · guest access · keep-me-signed-in · Caps Lock and strength hints |

---

## 5. Quick start

**Prerequisite:** Docker Desktop (Compose v2). Nothing else.

```bash
git clone https://github.com/warismittal/QueryAI.git && cd QueryAI
cp .env.example .env            # add an AI key — see §7.2 (Groq is free)
docker compose up --build
```

| URL | Service |
|---|---|
| http://localhost:13000 | Web app |
| http://localhost:18080/swagger-ui.html | Interactive API docs |
| http://localhost:18080/actuator/health | Health probe |

On macOS you can instead double-click **`Run QueryAI.command`** (start everything) and **`Run Tests.command`** (full test suite in Docker).

**Starter data** (`QUERYAI_DEMO_ENABLED=true`): sign in as `analyst@queryai.app` / `QueryAI@2026` to open the *Acme Commerce Analytics* workspace — a sample `commerce` database (31,586 rows: customers, products, orders, payments, reviews, inventory), a glossary, saved queries and an executive dashboard. QueryAI reads it through `queryai_reader`, a SELECT-only role.

> No AI key? Everything except natural-language questions still works, and the UI says so.

---

## 6. Local development

| Tool | Version |
|---|---|
| JDK | 21 |
| Maven | 3.9+ |
| Node.js | 20+ |
| Docker | for databases and integration tests |

```bash
# 1 · databases
docker compose up -d postgres mysql

# 2 · backend  →  http://localhost:8080
cd backend
OPENAI_API_KEY=… QUERYAI_DEMO_ENABLED=true mvn spring-boot:run

# 3 · frontend →  http://localhost:5173  (proxies /api to :8080)
cd frontend && npm install && npm run dev
```

Fully local AI with Ollama:

```bash
ollama pull qwen2.5-coder:7b
OPENAI_BASE_URL=http://localhost:11434 OPENAI_API_KEY=ollama OPENAI_MODEL=qwen2.5-coder:7b mvn spring-boot:run
```

---

## 7. Configuration reference

All configuration is environment-driven (`backend/src/main/resources/application.yml`). Values shown as *dev* must be replaced in production.

### 7.1 Core

| Variable | Default | Purpose |
|---|---|---|
| `QUERYAI_DB_URL` *or* `QUERYAI_DB_HOST` / `_PORT` / `_NAME` | `localhost:5432/queryai` | Application database |
| `QUERYAI_DB_USERNAME` / `QUERYAI_DB_PASSWORD` | `queryai` / *dev* | App DB credentials |
| `QUERYAI_DB_POOL_SIZE` | `15` | App DB pool size (use `5` on free tiers) |
| `PORT` | `8080` | HTTP port |

### 7.2 AI provider

| Option | Cost | Settings |
|---|---|---|
| **Groq** (recommended) | Free tier | `OPENAI_API_KEY=gsk_…` · `OPENAI_BASE_URL=https://api.groq.com/openai` · `OPENAI_MODEL=llama-3.3-70b-versatile` |
| **Ollama** (offline) | Free | `OPENAI_API_KEY=ollama` · `OPENAI_BASE_URL=http://host.docker.internal:11434` · `OPENAI_MODEL=qwen2.5-coder:3b` (8 GB) / `:7b` |
| **OpenAI** | Paid | `OPENAI_API_KEY=sk-…` · `OPENAI_MODEL=gpt-4o-mini` |
| **Anthropic** | Paid | `QUERYAI_LLM_PROVIDER=anthropic` · `ANTHROPIC_API_KEY=…` |

| Variable | Default | Purpose |
|---|---|---|
| `QUERYAI_AI_SEND_RESULT_SAMPLES` | `true` | Send ≤ 30 result rows for explanations; `false` = metadata only |
| `QUERYAI_EMBEDDINGS_PROVIDER` | `local` | `local` (built-in 512-d hashing), `openai` (any `/embeddings`), `none` |
| `QUERYAI_EMBEDDINGS_URL` / `_MODEL` / `_API_KEY` | — | Neural embeddings endpoint, e.g. Ollama `nomic-embed-text` |

### 7.3 Security

| Variable | Default | Purpose |
|---|---|---|
| `QUERYAI_JWT_SECRET` | *dev* | HS256 signing secret, ≥ 32 bytes |
| `QUERYAI_JWT_TTL_MINUTES` | `480` | Token lifetime |
| `QUERYAI_CREDENTIAL_KEY` | *dev* | Base64 32-byte AES-256 key for stored DB passwords |
| `QUERYAI_CORS_ORIGINS` | `localhost:5173,3000` | Allowed browser origins |
| `QUERYAI_AUTH_RATE_LIMIT` / `QUERYAI_AI_RATE_LIMIT` | `20` / `30` per min | Per-IP auth, per-user AI |
| `QUERYAI_BLOCKED_HOSTS` | cloud metadata IPs | Always-refused connection targets |

### 7.4 Starter data, guest access & uploads

| Variable | Default | Purpose |
|---|---|---|
| `QUERYAI_DEMO_ENABLED` | `false` | Seed starter account, workspace and connections |
| `QUERYAI_DEMO_PUBLIC` | `false` | Show **Continue as guest** (isolated ANALYST session) |
| `QUERYAI_WAREHOUSE_ENABLED` | `false` | Enable CSV uploads |
| `QUERYAI_WAREHOUSE_URL` / `_USERNAME` / `_PASSWORD` | app DB | Warehouse receiving uploads |
| `QUERYAI_WAREHOUSE_READER_USERNAME` / `_PASSWORD` | `queryai_reader` | Read-only role used to query uploads |
| `QUERYAI_WAREHOUSE_BOOTSTRAP_DEMO` | `false` | Load sample data into the warehouse (single-DB hosting) |
| `QUERYAI_MAX_UPLOAD_MB` / `QUERYAI_MAX_UPLOAD_ROWS` | `25` / `250000` | Upload limits |

Generate production secrets:

```bash
openssl rand -base64 48   # QUERYAI_JWT_SECRET
openssl rand -base64 32   # QUERYAI_CREDENTIAL_KEY
```

---

## 8. Deployment runbook

![Deployment](docs/diagrams/deployment.png)

One multi-stage `Dockerfile` builds the React app and the Spring Boot jar into a single Java 21 runtime image that serves both UI and API.

### 8.1 Render (blueprint, free tier)

| Step | Action |
|---|---|
| 1 | Push the repository to GitHub |
| 2 | Render → **New → Blueprint** → select the repo → **Apply** (`render.yaml` creates `queryai-db` and the `queryai` web service) |
| 3 | Service → **Environment** → set `OPENAI_API_KEY` (Groq key). JWT secret, credential key and reader password are generated automatically |
| 4 | Watch **Logs** until `Started QueryAiApplication`; health check: `/actuator/health` |
| 5 | Open the service URL → **Continue as guest** or register |

> Free instances sleep after inactivity; the first request may take ~1 minute.

### 8.2 Any container host

```bash
docker build -t queryai .
docker run -p 8080:8080 \
  -e QUERYAI_DB_URL=jdbc:postgresql://db:5432/queryai \
  -e QUERYAI_DB_USERNAME=… -e QUERYAI_DB_PASSWORD=… \
  -e QUERYAI_JWT_SECRET=… -e QUERYAI_CREDENTIAL_KEY=… \
  -e OPENAI_API_KEY=… queryai
```

Railway is supported through `railway.json`. Full details: [docs/DEPLOY.md](docs/DEPLOY.md).

### 8.3 Production checklist

- [ ] Real `QUERYAI_JWT_SECRET` and `QUERYAI_CREDENTIAL_KEY` (never the defaults)
- [ ] `QUERYAI_CORS_ORIGINS` set to your domain only
- [ ] Target databases connected with **SELECT-only** users
- [ ] HTTPS terminated in front of the service
- [ ] `.env` never committed (already in `.gitignore`)
- [ ] Single instance, or move rate limiting to Redis before scaling out

---

## 9. Operations & troubleshooting

| Endpoint | Purpose |
|---|---|
| `GET /actuator/health` | Liveness/readiness (used by Render) |
| `GET /api/v1/system/info` | Public: version, AI configured?, guest access enabled? |
| `GET /api/v1/admin/stats` | Platform statistics (ADMIN) |
| `GET /api/v1/audit` | Workspace audit log (ADMIN) |

| Symptom | Likely cause | Fix |
|---|---|---|
| Banner “AI not configured” / `503 LLM_NOT_CONFIGURED` | No `OPENAI_API_KEY` | Set the key and restart the service |
| `502` on questions | Provider down, bad model name, invalid key | Check logs; verify `OPENAI_BASE_URL` and `OPENAI_MODEL` |
| `429 RATE_LIMITED` | Rate limit or monthly AI quota reached | Wait, or raise the quota in Admin → Workspaces |
| Connection test fails at *host policy* | Private/metadata address blocked | Use a reachable public host or adjust `QUERYAI_BLOCKED_HOSTS` |
| `QUERY_TIMEOUT` | Query exceeded the source’s time limit | Add filters, or raise the per-source limit |
| Validation issue `RESOURCE_LIMIT` | `EXPLAIN` cost above ceiling | Aggregate further or add `WHERE` clauses |
| App crash on boot: credential key | Key not Base64 / not 32 bytes | Regenerate with `openssl rand -base64 32` |
| First request very slow on Render | Free instance waking up | Expected; upgrade plan to keep it warm |
| Flyway checksum error | A released migration was edited | Never edit `V*__*.sql`; add a new version |

Logs are structured by package (`com.queryai.*`); every pipeline failure is also visible to users in **History** with its stage, SQL and error.

---

## 10. Security model

| Control | Implementation |
|---|---|
| Authentication | BCrypt (cost 12) · HS256 JWT verified by Spring Security resource server (issuer + expiry) · timing-equalised login |
| Session model | Stateless; CSRF disabled because tokens travel in the `Authorization` header, not cookies |
| Authorisation | Workspace-scoped resources; non-members receive `404` (no existence leaks); role ranks `OWNER > ADMIN > ANALYST > VIEWER`; per-source grants |
| SQL safety | Seven layers — see [§3.1](#31-seven-layers-between-a-query-and-your-data) |
| Secrets at rest | Data-source passwords encrypted with AES-256-GCM (random 96-bit IV, 128-bit tag); never returned by the API |
| SSRF | `HostGuard` blocks link-local, metadata and configured hosts; JDBC identifiers restricted to a safe character set |
| Privacy | Server-side PII masking before results reach the UI, AI explanation, dashboards or exports |
| Abuse | Sliding-window rate limits (IP and user) · monthly AI quotas · full audit log |
| Hardening | `X-Content-Type-Options`, `X-Frame-Options: DENY`, strict referrer policy, CORS allow-list, no stack traces in responses |

Report vulnerabilities privately to the maintainers rather than in public issues.

---

## 11. API reference

OpenAPI: `/v3/api-docs` · Swagger UI: `/swagger-ui.html` · Base path: `/api/v1` · Auth: `Authorization: Bearer <jwt>`.

| Resource | Endpoints |
|---|---|
| Auth | `POST /auth/register` · `POST /auth/login` · `POST /auth/guest` · `GET /auth/me` |
| Profile | `GET/PUT /users/me` · `PUT /users/me/password` |
| Workspaces | `GET/POST /workspaces` · `GET/PUT/DELETE /workspaces/{id}` · members `GET/POST/PUT/DELETE` · `GET /workspaces/{id}/usage` |
| Connections | `GET/POST /datasources` · `GET/PUT/DELETE /datasources/{id}` · `POST /datasources/test` · `POST /datasources/{id}/test` · `GET/PUT /datasources/{id}/grants` |
| Schema | `GET /datasources/{id}/schema` · `POST …/schema/refresh` · `GET …/tables/{t}/preview` · `PUT …/annotations` · glossary CRUD |
| SQL | `POST /sql/validate` · `POST /sql/execute` |
| Analytics | `POST /analytics/analyze` · `POST /analytics/generate` · `POST /analytics/interpret` · `GET /analytics/overview` |
| Conversations · History | `GET /conversations` · `GET/PATCH/DELETE /conversations/{id}` · `GET /history` · `POST /history/{id}/feedback` · `POST /history/{id}/rerun` |
| Saved queries | CRUD · `POST /{id}/duplicate` · `GET /{id}/versions` · `POST /{id}/versions/{v}/restore` · `POST /{id}/run` |
| Dashboards | CRUD · `PUT /{id}/layout` · widget CRUD · `POST /{id}/widgets/{wid}/data` |
| Audit · Admin · Evaluation | `GET /audit` · `GET /admin/stats` · `GET/PUT /admin/users` · `PUT /admin/workspaces/{id}/quota` · `GET/POST /evaluation/cases` · `POST /evaluation/run` |

**Example**

```bash
curl -X POST http://localhost:18080/api/v1/analytics/analyze \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"dataSourceId": 1, "question": "Revenue by category, highest first"}'
```

**Error envelope** (every error, every endpoint):

```json
{ "timestamp": "…", "status": 400, "code": "VALIDATION_FAILED",
  "message": "Some fields need attention", "path": "/api/v1/…", "fieldErrors": { "email": "must be a well-formed email address" } }
```

| Status | Codes |
|---|---|
| 400 | `VALIDATION_FAILED` (blocked SQL is returned as `status: BLOCKED` with the validator’s issues) |
| 401 | `UNAUTHORIZED`, `INVALID_CREDENTIALS` |
| 403 / 404 / 409 | `FORBIDDEN` / `NOT_FOUND` / `CONFLICT` |
| 422 | `QUERY_FAILED`, `QUERY_TIMEOUT` |
| 429 | `RATE_LIMITED` (request rate or monthly AI quota) |
| 502 / 503 | `LLM_UNAVAILABLE`, `LLM_INVALID_OUTPUT` / `LLM_NOT_CONFIGURED` |

---

## 12. Data model

![ER diagram](docs/diagrams/er-diagram.png)

- `users` ⇄ `workspaces` is many-to-many through `workspace_members` (carries the role).
- A workspace owns `data_sources` (encrypted passwords), `saved_queries` (+ versions), `dashboards` (+ widgets), `conversations` (+ messages), `pii_policies` and `uploaded_tables`.
- `query_runs` records every execution; `audit_events` records security-relevant actions.
- `schema_embeddings` stores one pgvector embedding per table for semantic retrieval.
- Schema is owned by **Flyway** (`V1__core_schema.sql`, `V2__semantic_search_pii_uploads.sql`); Hibernate runs with `ddl-auto: none`.

---

## 13. Quality: testing & benchmark

![Test pyramid](docs/diagrams/test-pyramid.png)

```bash
./"Run Tests.command"            # everything in Docker; logs in logs/
cd backend  && mvn verify        # unit (surefire) + Testcontainers integration (failsafe)
cd frontend && npm test          # Vitest + Testing Library
```

| Layer | Count | Scope |
|---|---|---|
| Unit | 51 | SQL validator (60+ adversarial cases), AES-GCM, host guard, rate limiter, ranker, embeddings, CSV parsing, PII masking, prompts, orchestrator paths |
| Integration | 46 in 11 classes | Whole app on real **PostgreSQL 16 + pgvector** and **MySQL 8**; only the LLM is mocked |
| Frontend | 70 | Pages, components, API client, themes |

| Integration class | Proves |
|---|---|
| `AuthIT` | Registration, login, JWT, admin protection |
| `ConnectionAndSchemaIT` | Diagnostics, secrets never echoed, pgvector search |
| `SqlExecutionIT` · `MySqlIT` | Read-only execution, blocked writes/DDL, EXPLAIN, parameters |
| `AiAnalysisIT` · `AiQuotaIT` | Question → SQL → rows → chart → history; unsafe output blocked; quotas |
| `SavedQueriesAndDashboardsIT` | Versions, restore, live widgets, viewer rights |
| `HistoryAndAuditIT` | Filters, feedback, re-run, audit contents |
| `WorkspaceIsolationIT` | Outsiders get 404 on 20+ read paths and every write path |
| `CsvUploadIT` · `PiiMaskingIT` | Upload end-to-end; masking through aliases and expressions |

### Accuracy benchmark

```bash
node scripts/benchmark/run-benchmark.mjs --url http://localhost:13000
```

Execution accuracy: a prediction is correct when its result set matches the gold query’s.

<!-- BENCHMARK:START -->
![Benchmark](docs/diagrams/benchmark.png)

| Model | Overall | Easy (12) | Medium (16) | Hard (12) | Executable | Self-repairs |
|---|---|---|---|---|---|---|
| `qwen2.5-coder:3b` · Ollama · 8 GB M3 | **45.0%** | 75.0% | 50.0% | 8.3% | 90.0% | 6 |

A 3B local model is the floor; re-run with `llama-3.3-70b-versatile` (Groq) and paste `benchmark/results/latest.md` here.
<!-- BENCHMARK:END -->

**CI (GitHub Actions):** backend `mvn verify` · frontend typecheck, test, build · sample-database load check · benchmark when `GROQ_API_KEY` is set · Docker image build.

---

## 14. Codebase map

```
QueryAI/
├── backend/                         Spring Boot · Java 21 · Maven
│   └── src/main/java/com/queryai/
│       ├── analytics/               AnalysisOrchestrator — the pipeline
│       ├── ai/ (+ embedding/)       intent, retrieval, generation, interpretation, charts, LLM client
│       ├── sql/                     lexer, safety validator, EXPLAIN validation, read-only executor
│       ├── datasource/              connections, AES-GCM cipher, host guard, Hikari pool registry
│       ├── schema/                  introspection, snapshots, annotations, glossary
│       ├── pii/                     detection, policies, masking
│       ├── security/  user/         JWT, security config, rate limiting · accounts, auth, guest
│       ├── workspace/               tenancy, roles, access checks
│       ├── savedquery/ dashboard/   versioned queries · dashboards & widgets
│       ├── conversations/ history/  chat threads · query runs & feedback
│       ├── upload/                  CSV parser, type inference, warehouse
│       ├── audit/ admin/ evaluation/
│       └── common/ config/          errors, properties, starter data, SPA routing
│   └── src/main/resources/db/migration/   Flyway migrations
├── frontend/src/                    React · TypeScript
│   ├── pages/                       Landing, Auth, Home, Studio, Connections, SchemaExplorer, …
│   ├── components/                  ui, sql, results, schema, studio, upload, landing, layout
│   └── lib/                         api client, auth, theme, workspace context
├── database/                        sample commerce dataset + generator
├── benchmark/  scripts/             accuracy benchmark, tooling
├── docs/                            deployment guide, diagrams, reports
├── Dockerfile · docker-compose.yml · render.yaml · railway.json
└── Run QueryAI.command · Run Tests.command
```

**Package convention** — every feature package follows `XController → XService → XRepository → X (entity)` with `XDtos` records for API payloads. Cross-feature calls go through services, never repositories of another package.

---

## 15. Contributing

| Rule | Detail |
|---|---|
| Branches | `feature/<name>`, `fix/<name>` → pull request to `main` |
| Commits | Imperative, scoped: `sql: block COPY in validator` |
| Tests | New behaviour needs a unit test; new endpoints need an `*IT` case |
| Migrations | Add `V<n>__description.sql`; never edit a released migration |
| Secrets | Never commit `.env`, keys or real connection strings |
| Definition of done | `mvn verify` and `npm test` green · docs updated · no new warnings |

---

## 16. Limitations & roadmap

| Limitation | Roadmap |
|---|---|
| In-memory rate limiting (single instance) | Redis-backed limiter for horizontal scaling |
| Built-in embeddings are hashed lexical-semantic | Default to neural embeddings when available |
| Lexical validator, not a full SQL parser | Parser-based AST validation (defence already relies on read-only execution) |
| Accuracy on hard multi-join questions with small models | Few-shot reuse of verified question–SQL pairs |
| PostgreSQL & MySQL only | SQL Server, Oracle, Snowflake via new `DatabaseType` dialects |
| Dashboards query live on every view | Result caching with TTL; scheduled reports and alerts |
| Email/password only | SSO (OIDC / SAML) and row-level security |

---

## 17. Team & acknowledgements

Built as the **UCS553 Enterprise Web Application** mini project, Computer Science & Engineering Department, **Thapar Institute of Engineering & Technology, Patiala** (2026).

| Member | Roll no. | Ownership |
|---|---|---|
| **Waris** | 1024170155 | AI pipeline, SQL safety, benchmark, deployment |
| **Kanan** | 1024170164 | Frontend, saved queries, dashboards, conversations, CSV upload |
| **Samriddhi Gupta** | 1024170165 | Security, workspaces, data sources, PII, data model, testing |

**Guidance:** Dr. Kashish Kaushal and Dr. Jayendra Barua (Professor), CSED, TIET.

Built on Spring Boot, Spring AI, PostgreSQL, pgvector, React, Testcontainers and Ollama. Research foundations: Spider, DIN-SQL, DAIL-SQL and RAG; see the project report in `docs/`.
