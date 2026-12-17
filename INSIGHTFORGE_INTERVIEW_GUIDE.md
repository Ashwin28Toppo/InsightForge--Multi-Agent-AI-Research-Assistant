# InsightForge — Complete Interview Guide

## 1. Project Overview

### What InsightForge is
InsightForge is an authenticated full-stack AI research assistant. A user submits a natural-language research query. FastAPI creates an asynchronous job and runs a LangGraph research workflow. LangGraph plans the investigation, searches the live web through Tavily, optionally retrieves Qdrant vectors, merges evidence, extracts claims, fact-checks claims, creates citations and confidence, writes a Markdown report, and optionally criticizes the report. Next.js displays live progress and the final report.

The implemented backend is separate from the frontend: Next.js runs the browser UI, FastAPI exposes HTTP/SSE endpoints, PostgreSQL stores authenticated users and jobs, and Qdrant stores document vectors. Docker Compose deploys these services, and Caddy provides reverse proxy and HTTPS support.

### Problem solved
A normal language-model response can mix information from different sources and is difficult to audit. InsightForge divides research into explicit stages, preserves evidence and source metadata, separates claim extraction from fact checking, generates citations from collected evidence, and exposes progress. PostgreSQL and owner-scoped endpoints provide personal research history.

### Users
The project is appropriate for students, researchers, analysts, journalists, or developers who want a structured investigation with visible evidence and citations. The interface assumes an authenticated user: research submission and job/history endpoints require a session cookie.

### Why a multi-agent approach
The system is not implemented as one monolithic LLM call. Specialized stages have separate responsibilities:
- planning decides angles and RAG use;
- research obtains web/RAG material;
- evidence normalizes and merges sources;
- claim extraction identifies factual statements;
- fact checking evaluates statements against evidence;
- citation generation selects/deduplicates source metadata;
- confidence scoring computes a deterministic label;
- writing combines verified context into a report;
- critic reviews the draft when enabled.

This makes failure, progress, and verification boundaries visible. It also allows deterministic components, such as evidence merging and citations, to avoid unnecessary LLM calls.

### Implemented features
- Signup, login, logout and current-user lookup using Argon2 and JWT cookies.
- Authenticated, owner-scoped research jobs.
- In-memory fallback or PostgreSQL persistence.
- Async jobs with queued/running/completed/failed states.
- Live SSE progress and `/progress` polling fallback.
- LangGraph plan through critic pipeline.
- Tavily title/URL/snippet search.
- Optional Qdrant retrieval.
- PDF/DOCX/TXT ingestion, cleaning, chunking and embedding utilities.
- Evidence, claim, fact-check, citation, confidence and Markdown report state.
- Next.js report, source, evidence, citation and claim views.
- Copy/export Markdown, retry, local snapshots and server history.
- Docker Compose, Caddy HTTPS and deployment/health/backup scripts.

### Not confirmed from the codebase
The following are not confirmed as implemented: browser document upload, a document-ingestion API, automatic upload indexing, PDF/DOCX report export, shared workspaces, a quality benchmark suite, or production performance metrics.

---

## 2. Technology Stack

| Technology | What it is | Why this project uses it | Where/connection |
|---|---|---|---|
| Next.js 16 | React application framework | Renders pages, routes and server-compatible frontend structure. | `frontend/app`, standalone Docker build. Calls FastAPI through `NEXT_PUBLIC_API_BASE_URL`. |
| React 19 | UI component library | Interactive hooks, auth and research workspace state. | All `frontend/components` and `frontend/hooks`. |
| TypeScript | Typed JavaScript | API/result interfaces and safer frontend state. | `frontend/lib/types/api.ts`, components and hooks. |
| Tailwind CSS 4 | Utility-first CSS framework | Styling and layout. | `frontend/app/globals.css`, JSX class names. |
| FastAPI | Python async HTTP framework | API, Pydantic validation, dependencies and SSE responses. | `backend/app/api.py`, auth router. Runs under Uvicorn. |
| Uvicorn | ASGI server | Runs FastAPI in Docker/local development. | Dockerfile CMD. |
| Pydantic | Python data validation | Request, response and configuration models. | API/auth request classes and settings. |
| LangGraph | State-based workflow library | Explicit nodes, state, streaming, conditional routing and bounded loops. | `backend/app/graph/graph.py`, `nodes.py`, `state.py`. |
| LangChain | LLM/prompt/tool abstractions | Chat prompts, output parsers, structured output, tools and embeddings. | All agent chain modules and tools. |
| Groq / ChatGroq | Hosted LLM provider | Generates plans, claims, fact checks, report drafts and optional criticism. | `backend/app/agents/llm.py`; agents use `get_llm()`. |
| Tavily | Web-search API | Finds live titles, URLs and result snippets. | `backend/app/tools/web.py` `web_search`. |
| Requests / Beautiful Soup | HTTP and HTML parsing | Fetch and clean HTML for `scrape_url`. | `tools/web.py`. |
| Google Gemini embeddings | Embedding model | Converts document/query text to 768-dimensional vectors. | `rag/embeddings.py`; default model `gemini-embedding-2`. |
| Qdrant | Vector database | Stores and cosine-searches document chunk vectors. | `rag/vectorstore.py`; local or remote via `QDRANT_URL`. |
| PostgreSQL 16 | Relational database | Stores users and research jobs. | Docker Compose, SQLAlchemy/Alembic. |
| SQLAlchemy 2 async | ORM/session library | Models, async sessions and PostgreSQL queries. | `db/models.py`, `db/session.py`, `auth/users.py`, jobs store. |
| asyncpg | Async PostgreSQL driver | SQLAlchemy PostgreSQL connection. | `DATABASE_URL`, session engine. |
| Alembic | Schema migration tool | Creates and upgrades `users` and `research_jobs`. | `backend/alembic`. |
| Argon2id | Password-hash algorithm | Secure password storage via `argon2-cffi`. | `auth/security.py`. |
| PyJWT | JWT library | Signed access tokens carrying user UUID in cookie. | `auth/security.py`, `auth/deps.py`. |
| Docker / Compose | Container/build orchestration | Runs complete application and infrastructure stack. | Root Dockerfile, frontend Dockerfile, `docker-compose.yml`. |
| Caddy | Reverse proxy/TLS | Routes public traffic and handles HTTPS. | `deploy/Caddyfile`, Caddy Compose service. |
| Streamlit | Python UI framework | Separate synchronous demo/CLI-adjacent UI entry point. | Root `app.py`; it calls `run_research_pipeline`. |
| Pytest | Python test framework | Unit and integration tests with mocks/in-memory dependencies. | `backend/tests`. |

**Important frontend-auth connection:** JavaScript never reads the JWT. The backend sets an HttpOnly cookie; `apiFetch` sets `credentials: "include"` so browser calls send it.

---

## 3. Complete Folder and File Structure

```text
/
├── app.py
├── conftest.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── README.md
├── backend/
│   ├── alembic.ini
│   ├── alembic/
│   │   ├── env.py
│   │   └── versions/0001_initial.py
│   ├── app/
│   │   ├── api.py
│   │   ├── main.py
│   │   ├── agents/
│   │   ├── auth/
│   │   ├── core/
│   │   ├── db/
│   │   ├── graph/
│   │   ├── rag/
│   │   ├── repositories/
│   │   └── tools/
│   └── tests/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   └── public/
├── deploy/
└── scripts/
```

### Root files

**`app.py`**
- Purpose: Streamlit UI for the older/synchronous pipeline.
- `st.set_page_config`: configures title/layout.
- CSS: defines a dark presentation and progress/result cards.
- Submission: calls `run_research_pipeline(query, on_step=...)`.
- Receives: research query and node callback.
- Returns/displays: report and critic feedback.
- Connections: imports `settings` and `run_research_pipeline`; not the Next.js production UI.

**`conftest.py`**
- Purpose: test bootstrap.
- No test logic; ensures the project root is in `sys.path` so `backend` imports work.

**`Dockerfile`**
- Python 3.12 slim backend image.
- Installs `requirements.txt`, copies `backend/`, exposes 8000 and starts Uvicorn for `backend.app.api:app`.
- No API secrets are baked into the image.

**`docker-compose.yml`**
- Services: PostgreSQL 16, Qdrant latest, FastAPI backend, Next.js frontend and Caddy.
- Named volumes persist PostgreSQL, Qdrant and Caddy state.
- Backend receives API keys and database URL; frontend receives only public API base URL.
- Caddy publishes 80/443; backend/frontend/databases remain internal except local backend/frontend ports.

**`requirements.txt`**
- LangGraph/LangChain/LangChain Groq/Groq.
- Google GenAI embeddings.
- Tavily, BeautifulSoup, requests.
- Qdrant/pypdf/python-docx.
- FastAPI/Uvicorn/HTTPX.
- SQLAlchemy/asyncpg/Alembic.
- Argon2/PyJWT.
- Pytest.

### Backend entry and configuration

**`backend/app/api.py`**
- Purpose: main FastAPI transport and job lifecycle.
- `lifespan`: startup/shutdown logging.
- `unhandled_exception_handler`: logs the exception and sends only `Internal server error`.
- `request_observability_middleware`: attaches/validates `X-Request-ID` and structured logs.
- CORS: configured explicit origins, credentials and request headers.
- `store`: uses `PostgresJobStore` when `DATABASE_URL` exists; otherwise `InMemoryJobStore`.
- `ResearchRequest`: requires nonblank `query`, forbids extra fields.
- `health`: liveness only.
- `research`: authenticated; creates UUID job; calls `store.create`; schedules `_run_job`.
- `_run_job`: marks running, executes async pipeline in `asyncio.run`, records stages, marks completed/failed.
- status/history/progress endpoints: owner-scoped.
- SSE: observes job snapshots and emits queued/progress/completed/failed events.

**`backend/app/main.py`**
- `build_search_agent`: creates LangChain agent with `web_search`, but this helper is not the normal graph research path.
- `build_reader_agent`: creates scraper-agent helper; it is also not called by the graph.
- `build_research_context`: combines search and scraped text for legacy/utility use.
- `_to_application_result`: maps `report_draft` to `report`, preserving draft and defaulting `errors`.
- `run_research_pipeline`: synchronous LangGraph streaming entry.
- `arun_research_pipeline`: async graph invoke.
- `arun_research_pipeline_streaming`: async graph stream; callback receives logical stages.
- Returns: application-level state dictionary.

**`backend/app/core/config.py`**
- `Settings` loads environment and `.env` values.
- Main groups: API keys, LLM, loop, token/character budgets, Tavily, embeddings, Qdrant, chunking, retrieval, storage, CORS, job TTL, PostgreSQL and JWT cookies.
- `settings = Settings()` is the module-level configuration object.

### Graph files

**`backend/app/graph/state.py`**
- `EvidenceItem`: web/RAG text and provenance.
- `FactCheck`: claim, verdict, confidence and evidence references.
- `Citation`: index, source type/title/URL/document/page/chunk.
- `RetrievedChunk`: text, score and metadata.
- `DocumentRef`: document ID/name/type.
- `ResearchPlan`: angles and `use_rag`.
- `ResearchState`: optional fields used and produced throughout LangGraph.

**`backend/app/graph/graph.py`**
- `_research_graph_node`: calls `nodes.research_node`.
- `_fact_check_graph_node`: calls `nodes.fact_check_node`.
- `_route_after_critic`: delegates to `route_research`.
- `_increment_rounds_node`: increments `research_rounds`.
- `build_research_graph`: creates `StateGraph(ResearchState)`, adds nodes/edges and compiles it.
- `research_graph`: module-level compiled graph.

**`backend/app/graph/nodes.py`**
- `plan_node`: calls `plan_research(query)` and returns `research_plan`.
- `_default_web_research`: invokes Tavily, extracts URLs.
- `_to_state_chunk`, `_doc_refs_from_chunks`: convert vector hits to state shape.
- `_default_rag_retrieval`: calls `search_knowledge_base(query)`.
- `research_node`: web always; RAG only if plan `use_rag` is true.
- `_web_evidence_from_state`: converts web summary/source URLs to evidence.
- `_state_chunks_to_rag_evidence`: converts state chunks to evidence.
- `evidence_node`: merges web and RAG evidence.
- `claim_extraction_node`: combines search/extracted text and calls `extract_claims`.
- `fact_check_node`: batch fact-checks state claims.
- `citation_node`: calls `generate_citations`.
- `confidence_node`: calls `calculate_confidence`.
- `_build_writer_research`: formats evidence, claims, facts, citations and confidence.
- `writer_node`: invokes `writer_chain`.
- `_extract_critic_score`: parses `Score: X/10`.
- `critic_node`: invokes critic only if enabled.

### Agent files

**`planner.py`**
- `planner_prompt`, `_default_chain`, `_fallback_chain`.
- `plan_research`: validates query, tries structured output, then plain JSON parsing.
- `_validate_plan`, `_parse_json_plan`: reject malformed output.

**`llm.py`**
- `parse_retry_seconds`: reads `Retry-After` or Groq text.
- `RateLimitResilientChatGroq`: retries sync and async 429/connection/timeout/5xx calls.
- `get_llm`: cached shared Groq model.

**`evidence.py`**
- `_evidence_id`: deterministic hash provenance ID.
- `web_results_to_evidence`: converts raw search dictionaries.
- `rag_chunk_to_evidence`: converts vector hit.
- `retrieve_rag_evidence`: delegates to vector search.
- `merge_evidence`: validates, deduplicates, scores/ranks and renumbers evidence.

**`claim_extractor.py`**
- `_ClaimsOutput`, claim prompt and primary/fallback chains.
- `extract_claims`: returns no claims for empty context; otherwise invokes structured/JSON fallback and normalizes/deduplicates.

**`fact_checker.py`**
- Primary and fallback per-claim chains plus batched chains.
- `fact_check_claims`: validates claims/evidence; returns deterministic insufficient checks for no evidence.
- Supports `batch=True` in the graph.
- `_coerce_fact_check`/batched parsing enforce verdicts/confidence and valid evidence IDs.

**`citation.py`**
- Fully deterministic; it does not call an LLM.
- `_normalize_evidence`, `_fact_check_reference_sets`, `_provenance_key`, `_to_citation`.
- `generate_citations`: deduplicates web URLs or RAG provenance, prioritizes supported/contradicted evidence and assigns `[1]` etc.

**`confidence.py`**
- `confidence_score`: evidence presence, evidence mean, citation coverage and signed fact confidence.
- Formula: 55% fact score, 30% evidence score, 15% citation score.
- `calculate_confidence`: high >=0.75, medium >=0.50, otherwise low.
- `route_research`: complete for high; additional research for medium/low until maximum; insufficient afterward.

**`writer.py`**
- `writer_prompt` asks for Introduction, minimum four Key Findings with `[n]` citations, Conclusion and Sources.
- `writer_chain` pipes prompt, shared LLM and string parser.

**`critic.py`**
- `critic_prompt` and `critic_chain`.
- Reviews report and asks for exact score/strength/areas/verdict format.
- The default node setting does not execute this chain.

### RAG files

**`rag/schemas.py`**
- Dataclasses `PageContent`, `DocumentContent`, `Chunk` for extraction, document and chunk metadata.

**`rag/cleaning.py`**
- `clean_text`: Unicode normalization, character removal, line-ending and spacing cleanup.
- `clean_pages`: cleans page objects without removing page numbers.

**`rag/ingestion.py`**
- Custom ingestion exceptions and supported `.pdf/.docx/.txt`.
- `ingest_document`: validates file, assigns UUID and extracts cleaned pages.
- `_ingest_pdf`, `_ingest_docx`, `_ingest_txt`: format-specific extraction.

**`rag/chunking.py`**
- `chunk_document`: validates size/overlap, uses recursive character splitting and creates UUID chunks without spanning PDF pages.

**`rag/embeddings.py`**
- `SUPPORTED_PROVIDERS=("google",)`.
- `get_embeddings`: provider factory.
- `_get_google_embeddings`: validates key/model/dimension and creates Gemini embeddings with `RETRIEVAL_DOCUMENT`.

**`rag/vectorstore.py`**
- process-wide cached Qdrant clients; thread lock for local storage.
- `_ensure_collection`: creates cosine collection if absent.
- `get_vector_store`: creates LangChain Qdrant store.
- `index_chunks`: delete old document points, add text/metadata/IDs.
- `RetrievedChunk`: application-level search result.
- `search_knowledge_base`: validates query, performs similarity search, applies threshold/top-k/document filter and sorts.

### Web tools

**`tools/web.py`**
- `_get_tavily_client`: cached Tavily client.
- `web_search`: Tavily search tool, formatting title/URL/snippet text.
- `scrape_url`: fetch and clean HTML, catching exceptions.
- `format_search_results`: builds text.
- `fetch_url`: requests GET with timeout/user agent.
- `extract_clean_text`: BeautifulSoup noise removal/truncation.
- `extract_urls`: ordered unique HTTP URLs.

### Authentication and database files

**`auth/security.py`**
- `validate_password`, `hash_password`, `verify_password`.
- `create_access_token`, `decode_access_token`.
- Argon2 and HS256 JWT settings.

**`auth/users.py`**
- `normalize_email`, `get_user_by_email`, `get_user_by_id`, `create_user`.

**`auth/deps.py`**
- `_unauthorized`.
- `get_current_user_id`: reads cookie and validates JWT.
- `get_current_user`: loads user by UUID.

**`auth/router.py`**
- Pydantic signup/login/user schemas.
- `_set_auth_cookie`, `_clear_auth_cookie`.
- signup, login, me and logout endpoints.

**`db/base.py`**
- Declarative SQLAlchemy `Base`.

**`db/models.py`**
- `User` and `ResearchJob` mapped classes.
- User has unique email and research_jobs relationship.
- ResearchJob has UUID, owner FK, status/progress/result/error/timestamps.

**`db/session.py`**
- lazy engine/sessionmaker and `get_db` request session dependency.

**`repositories/jobs.py`**
- `JobRecord`, `JobStore` interface and thread-safe `InMemoryJobStore`.

**`repositories/jobs_postgres.py`**
- `_SyncBridge` runs async SQLAlchemy on a dedicated loop.
- `PostgresJobStore` implements create/get/update/delete/list/cleanup/lifecycle.

### Alembic

**`backend/alembic/env.py`**
- Configures SQLAlchemy URL and imports model metadata for migrations.

**`0001_initial.py`**
- Creates `users`, `research_jobs`, indexes, FK and status check constraint.

### Frontend app files

**`frontend/app/layout.tsx`**
- `Syne`, `DM_Sans`, `DM_Mono`, global CSS and `AuthProvider`.

**`frontend/app/page.tsx`**
- `Home`: auth-gated composer, local recent history and pipeline overview.
- Calls `submitResearch`, stores last query, routes to research workspace.

**`frontend/app/research/[jobId]/page.tsx`**
- Resolves auth/job ID.
- Runs `useResearchJob` and `useResearchStream`.
- Refreshes status on terminal SSE event.
- Saves completed local snapshots.
- Retry creates a new job.
- Renders timeline, report and traceability rail.

**`frontend/app/history/page.tsx`**
- Auth gate, fetches server history, search/filter/skeleton/error states.

**`frontend/app/auth/page.tsx`**
- Authentication interface.

**`frontend/app/error.tsx`**, **`not-found.tsx`**, **`frontend/app/history/[jobId]/page.tsx`**
- Error/404 and historical job route surfaces.

### Frontend components
Every component directory contains UI for a separate concern:
- `auth/AuthGate.tsx`, `SignInPrompt.tsx`: conditional auth UI.
- `citations/CitationPanel.tsx`: citation list.
- `claims/FactCheckList.tsx`: claim verdict display.
- `evidence/EvidencePanel.tsx`: evidence text and provenance.
- `feedback/EmptyState.tsx`, `Skeleton.tsx`: empty/loading states.
- `history/HistoryItem.tsx`: job history row.
- `layout/AppShell.tsx`, `BottomTabBar.tsx`, `TraceabilityRail.tsx`: navigation/traceability layout.
- `progress/ProgressTimeline.tsx`: stage progress.
- `report/MarkdownRenderer.tsx`, `ReportViewer.tsx`: Markdown/copy/export.
- `research/ResearchComposer.tsx`: query submission.
- `ui/ConfidenceBadge.tsx`, `StatusBadge.tsx`: status labels.

### Frontend hooks and libraries
- `useHealth.ts`: health API polling/state.
- `useResearchJob.ts`: status/result fetch and abort handling.
- `useResearchStream.ts`: SSE plus polling fallback.
- `lib/api/client.ts`: request IDs, credentials and error parsing.
- `lib/api/auth.ts`, `research.ts`, `health.ts`: endpoint wrappers.
- `lib/auth/auth-context.tsx`: `/auth/me` session provider.
- `lib/sse/research-stream.ts`: EventSource parsing/backoff.
- `lib/types/api.ts`: frontend API/result interfaces.
- `lib/utils/normalize.ts`: defensive opaque-result conversion.
- `lib/utils/errors.ts`, `url.ts`: user-readable errors and URLs.
- `lib/history/store.ts`: browser local history.
- `lib/constants/pipeline.ts`: UI stage labels.

### Tests
The backend test suite includes API, auth, authorization, history, graph, nodes, pipeline, state, repository, PostgreSQL jobs, chunks, cleaning, embeddings, ingestion, vector store, web tools, agents, confidence, evidence, claims, fact checking, citations, planner and LLM/prompt/config tests. Tests use fake graphs/chains, fake embeddings and in-memory Qdrant.

**No frontend test suite was confirmed.**

---

## 4. Complete Application Workflow

1. The user enters a query in `ResearchComposer`, which trims text and requires at least one nonblank character.
2. Home/Workspace calls `submitResearch(query)`.
3. `apiFetch` sends `POST /research`, JSON `{query}`, cookie credentials and `X-Request-ID`.
4. FastAPI validates the Pydantic body, rejects extra fields and derives the owner from the cookie.
5. A UUID job is created as queued. PostgreSQL or memory is selected by `DATABASE_URL`.
6. FastAPI schedules `_run_job`.
7. `_run_job` marks running and executes `arun_research_pipeline_streaming`.
8. `plan_node` calls `plan_research`, producing research angles and `use_rag`.
9. `research_node` always invokes Tavily in `_default_web_research`; it formats titles/URLs/snippets and extracts URLs.
10. If the plan enables RAG, `search_knowledge_base` embeds the query and retrieves Qdrant chunks.
11. `evidence_node` creates web evidence and RAG evidence, merges and renumbers them.
12. `claim_extraction_node` extracts normalized checkable claims from research and evidence.
13. `fact_check_node` batch-checks each claim against evidence.
14. `citation_node` deterministically converts evidence to numbered citations.
15. `confidence_node` calculates 55% facts + 30% evidence + 15% citation coverage.
16. `writer_node` builds a research block and invokes the writer chain.
17. `critic_node` reviews the draft only when enabled.
18. The critic router either ends or increments rounds and loops to research.
19. `_to_application_result` maps `report_draft` to `report`.
20. `_run_job` stores completed result or failed safe error.
21. SSE emits stage state; frontend status fetch loads the final result.
22. Report and traceability components display report, sources, evidence, claims, fact checks and citations.

```mermaid
flowchart TD
  A[ResearchComposer] --> B[POST /research]
  B --> C[plan_node]
  C --> D[research_node]
  D -->|Tavily| E[Web text and URLs]
  D -->|use_rag| F[Qdrant retrieval]
  E --> G[evidence_node]
  F --> G
  G --> H[claim_extraction_node]
  H --> I[fact_check_node]
  I --> J[citation_node]
  J --> K[confidence_node]
  K --> L[writer_node]
  L --> M[critic_node]
  M -->|complete or insufficient| N[END]
  M -->|additional_research| O[increment_rounds]
  O --> D
  N --> P[Store result]
  P --> Q[SSE/status]
  Q --> R[Next.js report]
```

---

## 5. Agent and LangGraph Explanation

### Exact order
`plan → research → evidence → claim_extraction → fact_check → citation → confidence → writer → critic → conditional routing`.

### Responsibilities
- **plan:** angles and RAG decision.
- **research:** Tavily; optional Qdrant.
- **evidence:** normalized source items.
- **claim_extraction:** factual, checkable claims.
- **fact_check:** supported/contradicted/insufficient verdicts.
- **citation:** numbered provenance.
- **confidence:** deterministic label.
- **writer:** Markdown report.
- **critic:** optional report review.
- **increment_rounds:** bounded loop counter.

### State
`ResearchState` is optional at every stage. Key fields include query, plan, search text, sources, retrieved chunks, evidence, claims, fact checks, citations, confidence, draft/final report, critic feedback/score, documents, errors and rounds.

### Edges
Linear edges connect every stage. After critic, `route_research` chooses `complete`, `insufficient` or `additional_research`. High confidence ends. Medium/low may loop only until `RESEARCH_LOOP_MAX_ROUNDS`. Default is zero.

### Termination
The graph ends when confidence is high, the configured maximum prevents another research round, or the loop option is off. LangGraph itself does not impose an additional internal maximum; the application supplies it through route state/settings.

### Errors/retries
Groq calls retry 429 and transient network/timeout/5xx. JSON fallback handles malformed structured planner/claim/fact output. A graph exception marks the job failed rather than silently producing a partial report.

---

## 6. RAG and Vector Database

RAG infrastructure exists, but no confirmed browser upload or document-ingestion API call is present.

1. `ingest_document` validates PDF/DOCX/TXT and assigns UUID/document metadata.
2. PDF text is extracted page by page; DOCX/TXT use one page or no page number.
3. `clean_text` normalizes Unicode, control characters, line endings and spacing.
4. `chunk_document` uses 1000-character chunks with 150-character overlap and recursive separators.
5. Gemini embeddings use `gemini-embedding-2` and 768 dimensions.
6. Qdrant receives text and metadata as vector points.
7. Re-indexing deletes only the document ID's previous points.
8. Query text is embedded and searched against Qdrant cosine vectors.
9. Default top-k is 5 and threshold is 0.5.
10. Hits become RAG evidence and enter claim/fact/writer contexts.

This grounding applies only when `research_plan.use_rag=true`.

---

## 7. Database Design

### PostgreSQL
**`users`**
- UUID primary key.
- unique email string.
- text password hash.
- nullable name.
- timezone-aware timestamps.

**`research_jobs`**
- UUID primary key, equal to API job ID.
- nullable UUID user foreign key to `users.id`, cascade delete.
- text query.
- status string with queued/running/completed/failed check.
- current step and JSONB completed steps.
- JSONB result.
- error/confidence/report/duration/timestamps.

Jobs are created at submission, updated by the worker, read for status/history and cleaned if terminal beyond TTL. SQLAlchemy async sessions access PostgreSQL. The PostgreSQL store bridges async database calls through a dedicated event-loop thread.

### Qdrant
Qdrant stores chunk vectors and metadata, not relational job/user records. Collections use cosine distance. Docker sets remote Qdrant URL; local mode uses `qdrant_storage`.

---

## 8. API Documentation

| Endpoint | Purpose/request/response/auth/errors |
|---|---|
| `GET /health` | Public liveness; `{status:"ok"}`. |
| `POST /auth/signup` | `{email,password,name?}`; normalizes email; Argon2 hash; sets HttpOnly cookie; 201 user, 409 duplicate, 422 validation. |
| `POST /auth/login` | `{email,password}`; generic 401 if invalid; sets cookie. |
| `POST /auth/logout` | Clears cookie; 204. |
| `GET /auth/me` | Cookie required; safe public user or 401. |
| `POST /research` | Cookie required; `{query}` only; blank/extra fields rejected; 202 `{job_id,status:"queued"}`. |
| `GET /research/history` | Cookie required; owner jobs newest first. |
| `GET /research/{job_id}` | Cookie required; status/result/error; unknown/other/expired = 404. |
| `GET /research/{job_id}/progress` | Cookie required; current/completed stages. |
| `GET /research/{job_id}/stream` | Cookie required; SSE queued/progress/completed/failed. Full result is fetched separately. |

Every response carries `X-Request-ID`. Unhandled exceptions return safe 500 JSON.

**Example**
`POST /research` body `{"query":"What is RAG?"}` returns `{"job_id":"<uuid>","status":"queued"}`.

---

## 9. Important Code Explained

- `api.research` never accepts a client owner ID; it derives ownership from `get_current_user_id`.
- `_run_job` bridges async graph execution into a background thread and updates job lifecycle.
- `build_research_graph` contains all nodes and routing.
- `plan_research` has structured output plus JSON fallback.
- `_default_web_research` calls Tavily directly instead of a looping search agent.
- `extract_claims` skips LLM calls for empty content and deduplicates.
- `fact_check_claims(..., batch=True)` evaluates all claims in one call.
- `generate_citations` is deterministic; it does not create source URLs.
- `confidence_score` combines fact verdicts, evidence, and citation coverage.
- `writer_node` formats evidence/facts/citations and invokes writer chain.
- `get_llm` caches one rate-limit-resilient Groq model.
- `apiFetch` sends cookies and request IDs and converts HTTP failures.
- `useResearchStream` starts SSE, reconnects with backoff and falls back to polling.

Small actual-code ideas:
- Report mapping: `mapped["report"] = mapped["report_draft"]`.
- Loop: `research_rounds = previous + 1`, then edge back to research.
- Unknown owner: API returns 404 rather than 403.
- Critic default: node performs no LLM call when `run_critic=false`.

---

## 10. Error Handling and Reliability

- Tavily failure propagates to the research node and fails the job.
- `scrape_url` catches exceptions and returns a failure string, but it is not called by the normal graph.
- Structured planner/claim/fact failures fall back to plain JSON parsing; final failures propagate.
- Graph/node exceptions mark the job failed rather than emitting a partial successful report.
- Groq 429 waits server-suggested delay or a default; connection/timeout/5xx use capped backoff.
- SSE retries six times and falls back to polling.
- 404/terminal states stop reconnecting/polling.
- Default loop maximum is zero, preventing unintended repeated research.

---

## 11. Testing and Evaluation

Run:

```bash
pytest backend/tests
```

Tests cover API/job lifecycle, auth/authorization/history, graph topology/routing, nodes/pipeline, planner/agents, web helpers, RAG ingestion/chunking/cleaning/embeddings, Qdrant, PostgreSQL store and configuration. Fake graphs/chains and in-memory Qdrant avoid external calls.

No frontend test suite or quality benchmark suite was confirmed.

**Manual test:** start Docker, sign up, submit a factual query, watch stages, inspect report/evidence/claims/citations, retry, open history and test logout/another-user 404.

**Evaluate:** source relevance, real URLs/documents, claim support, citation correctness and unsupported report statements.

---

## 12. Deployment and Environment Setup

```bash
cp .env.example .env
docker compose up -d --build
docker compose exec backend sh -c "cd /app/backend && alembic upgrade head"
```

Ports: backend `8000`, frontend `3001`.

Backend standalone:

```bash
uvicorn backend.app.api:app --host 127.0.0.1 --port 8000
```

Frontend standalone:

```bash
cd frontend
npm install
npm run dev
```

Variable names include `GROQ_API_KEY`, `TAVILY_API_KEY`, `GOOGLE_API_KEY`, `AUTH_JWT_SECRET`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL`, `QDRANT_URL`, `NEXT_PUBLIC_API_BASE_URL`, `CORS_ORIGINS`, plus model/RAG/web settings.

Compose runs PostgreSQL, Qdrant, backend, frontend and Caddy. Caddy exposes 80/443 and routes `/auth/*`, `/research/*`, `/health` to FastAPI and all remaining paths to Next.js. Deploy scripts run migrations and health checks.

---

## 13. Interview Preparation

### 60-second explanation
“InsightForge is an authenticated Next.js/FastAPI research assistant. A submitted query creates an asynchronous job; LangGraph plans, searches Tavily, optionally retrieves Qdrant evidence, extracts and fact-checks claims, creates citations and confidence, writes a report and optionally criticizes it. SSE and polling expose progress, PostgreSQL stores users/jobs and Docker/Caddy deploy the stack.”

### 2-minute explanation
Add exact node order, owner-derived authentication, HTTP 202 job lifecycle, 55/30/15 confidence formula, 1000-character RAG chunks and 150-character overlap, 768-dimensional Gemini embeddings, cosine Qdrant retrieval, report mapping and bounded critic routing. Mention that critic and loop are off/zero by default.

### Role
The code evidences integrated agent, API, auth, persistence, RAG, frontend, tests and deployment work. Individual Git authorship is **Not confirmed from the codebase**.

### 20 interview questions
1. **Why LangGraph?** Explicit state, nodes, streaming and conditional routing.
2. **What is RAG?** Retrieve relevant stored text and add it to LLM context.
3. **How do embeddings work?** Text becomes numeric vectors for similarity search.
4. **How does cosine search work?** Compares vector angle; Qdrant returns ranked chunks.
5. **Why PostgreSQL and Qdrant?** Relational jobs/users versus vector chunks.
6. **How does auth work?** Argon2 password hashes and PyJWT HttpOnly cookie.
7. **Why async jobs?** Long research returns quickly via HTTP 202.
8. **How does SSE work?** Backend emits job state snapshots and frontend reconnects/polls.
9. **How is confidence calculated?** 55% fact, 30% evidence, 15% citation coverage.
10. **How are citations created?** Deterministically from evidence provenance.
11. **How are claims extracted?** Structured LLM output plus JSON fallback and normalization.
12. **How are claims fact-checked?** Batched against evidence, with three verdict types.
13. **How is the graph state shared?** `ResearchState` partial updates merge between nodes.
14. **How is loop bounded?** `RESEARCH_LOOP_MAX_ROUNDS` plus round counter.
15. **Why direct Tavily instead of an agent?** Fewer LLM/tool turns and lower free-tier pressure.
16. **How are web sources preserved?** URLs extracted and evidence/citations store metadata.
17. **How are database jobs isolated?** `user_id` owner scope and 404 for mismatch.
18. **How does PostgreSQL fallback work?** Missing `DATABASE_URL` selects memory store.
19. **How are Groq 429s handled?** Server delay or fallback wait with retries.
20. **How is report result returned?** Graph draft maps to `report`, worker stores it and status fetches it.

### 10 difficult follow-ups
1. How would you make jobs idempotent and prevent duplicate submission?
2. How would you replace threads with distributed workers/queue?
3. How would you isolate user document collections in RAG?
4. How would you refresh vectors when embedding/chunk models change?
5. How would you evaluate citation precision and report factuality?
6. How would you handle partial Tavily failures and source freshness?
7. How would you add strict output schemas and automatic retries?
8. How would you secure cross-origin cookies/SSE and Redis jobs?
9. How would you reduce context/window cost in repeated rounds?
10. How would you trace latency, cost and node failures in production?

### Weaknesses
1. Critic is disabled by default.
2. Research loop is zero rounds by default.
3. RAG exists but upload workflow is not confirmed.
4. Scraper exists but is not the main graph path.
5. No frontend tests or quality benchmarks are confirmed.

Honest discussion: present these as deliberate defaults or missing future integration, not hidden strengths.

### Improvements
1. Add authenticated upload/indexing and document-scoped retrieval.
2. Add Redis/Celery-style queue, workers and idempotency.
3. Add research/citation/factuality benchmarks.
4. Add reranking and source freshness.
5. Add PDF/DOCX export and shared workspaces.

---

## 14. File-to-Workflow Reference

| Workflow step | File | Function/class |
|---|---|---|
| Query UI | `frontend/components/research/ResearchComposer.tsx` | `handleSubmit` |
| Submit API | `frontend/lib/api/research.ts` | `submitResearch` |
| Create job | `backend/app/api.py` | `research` |
| Run pipeline | `backend/app/api.py` | `_run_job` |
| Graph | `backend/app/graph/graph.py` | `build_research_graph` |
| Plan | `backend/app/graph/nodes.py` | `plan_node` |
| Search/RAG | `backend/app/graph/nodes.py` | `research_node` |
| Evidence | `backend/app/agents/evidence.py` | `merge_evidence` |
| Claims | `backend/app/agents/claim_extractor.py` | `extract_claims` |
| Facts | `backend/app/agents/fact_checker.py` | `fact_check_claims` |
| Citations | `backend/app/agents/citation.py` | `generate_citations` |
| Confidence | `backend/app/agents/confidence.py` | `calculate_confidence` |
| Writer | `backend/app/graph/nodes.py` | `writer_node` |
| Critic | `backend/app/agents/critic.py` | `critic_chain` |
| Progress | `frontend/hooks/useResearchStream.ts` | `useResearchStream` |
| Persistence | `backend/app/repositories/jobs_postgres.py` | `PostgresJobStore` |

---

## 15. Final Revision Notes

### Important files
`api.py`, `main.py`, `graph/graph.py`, `graph/state.py`, `graph/nodes.py`, `agents/llm.py`, `rag/vectorstore.py`, `db/models.py`, `auth/security.py`, `useResearchStream.ts`, `docker-compose.yml`.

### Important functions
`research`, `_run_job`, `arun_research_pipeline_streaming`, `build_research_graph`, `plan_node`, `research_node`, `evidence_node`, `claim_extraction_node`, `fact_check_node`, `citation_node`, `confidence_node`, `writer_node`, `critic_node`, `search_knowledge_base`, `generate_citations`, `useResearchStream`.

### 10-step workflow
1. Submit query.
2. Authenticate and create queued job.
3. Plan.
4. Search/RAG.
5. Merge evidence.
6. Extract claims.
7. Fact-check.
8. Cite and score.
9. Write and optionally critic.
10. Store and stream/fetch report.

### Key concepts
LangGraph state, async HTTP jobs, owner-scoped auth, deterministic verification/citations, RAG chunking and cosine search, SSE fallback, PostgreSQL/Qdrant separation and Docker/Caddy deployment.

### Do not claim
Do not claim document upload is complete, main graph scraping is active, critic/loop are enabled by default, PDF/DOCX export exists, frontend tests exist or quality/performance is measured unless code evidence is found later.
