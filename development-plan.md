# Regulatory Change Management — Phased Development Plan

> Project: 431-regulatory-change-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` files. The product is an **AI-native, API-first Regulatory Change Management (RCM) platform**: it ingests regulatory updates from government open-data APIs, extracts structured obligations with an LLM, maps obligations to internal controls and policies, routes impact assessments through configurable workflows, tracks remediation tasks, and produces examination-ready audit trails.

The data model follows **data-model-suggestion-3 (Hybrid Relational + JSONB on PostgreSQL)**. This is chosen over the pure-normalised model (suggestion 1) because regulatory metadata varies wildly by jurisdiction (a Federal Register docket vs. an EU CELEX/ELI identifier) and AI extraction payloads evolve rapidly — JSONB absorbs this without migrations. It is chosen over event sourcing (suggestion 2) and the Neo4j hybrid (suggestion 4) because both add operational complexity disproportionate to an accessible, mid-market, self-hostable product; suggestion 3 stays in a single PostgreSQL engine while keeping strict foreign keys for the stable workflow domain. The normalised core tables from suggestion 1 form the relational backbone; the dedicated immutable `audit_log` pattern (also reinforced by suggestion 2's "audit by construction" argument) is implemented as an append-only table populated transactionally.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | Python 3.12 | The core value proposition is LLM-driven obligation extraction and semantic search; the mature AI/NLP ecosystem (openai, anthropic, sentence-transformers, pgvector clients) is Python-first. Government feed parsing (feedparser, lxml) is also strongest here. |
| API framework | FastAPI | Native async (essential for fan-out feed polling and concurrent LLM calls), automatic OpenAPI 3.1 generation (standards.md requires the platform publish its own OpenAPI spec), and Pydantic validation that doubles as the JSON Schema layer (standards.md: JSON Schema 2020-12). |
| Data validation | Pydantic v2 | Request/response models, config models, and JSONB payload validation. Pydantic emits JSON Schema, satisfying the JSON Schema 2020-12 alignment in standards.md. |
| Database | PostgreSQL 16 + pgvector | Hybrid relational+JSONB model (suggestion 3). pgvector co-locates regulation/obligation embeddings with source data for semantic similarity search. tsvector full-text for MVP search. RLS for tenant isolation. |
| ORM / DB access | SQLAlchemy 2.0 (async) + asyncpg | Async ORM matching FastAPI; supports JSONB columns, `Vector` type via pgvector-sqlalchemy, and partitioned tables via raw DDL in migrations. |
| Migrations | Alembic | Version-controlled, auditable DDL (standards.md regulated-industry expectation). Autogenerate from SQLAlchemy models, hand-edit for partitions/triggers. |
| Task queue | Celery + Redis | Async workloads: scheduled feed polling, LLM extraction jobs, embedding generation, escalation reminders, external ticket sync. Celery Beat drives periodic ingestion. |
| Cache / broker | Redis 7 | Celery broker + result backend, rate-limit counters, session/notification fan-out. |
| LLM provider | Provider-abstracted (Anthropic Claude + OpenAI), default Claude | Obligation extraction, impact scoring, classification, NL Q&A. Abstraction layer (`LLMClient` protocol) allows self-hosted/local models for on-prem deployments. |
| Embeddings | OpenAI text-embedding-3-large (1536-dim) with local fallback (bge-large) | 1536-dim matches the `VECTOR(1536)` columns in the data models. Local sentence-transformers fallback for air-gapped self-hosting. |
| Auth | OAuth 2.0 + OIDC (Authlib), JWT bearer tokens | standards.md mandates OAuth 2.0 (RFC 6749) and OIDC for enterprise SSO (Azure AD, Okta). Local password auth for MVP self-host. |
| Frontend | Next.js 15 (React, TypeScript) + shadcn/ui + TanStack Query | Dashboard, regulatory feed, obligation register, impact-assessment wizard, task board, compliance heat map. API-first means the SPA consumes the same public REST API third parties use. |
| Background scheduling | Celery Beat | Periodic source polling (`poll_frequency_minutes`), daily compliance snapshots, deadline/escalation sweeps. |
| Object storage | S3-compatible (boto3 / MinIO for self-host) | Task evidence attachments, regulation full-text archives. |
| Containerisation | Docker + docker-compose | Self-hosted and cloud deployment (README). Compose bundles API, worker, beat, Postgres, Redis, MinIO, frontend. |
| Testing | pytest + pytest-asyncio + httpx + testcontainers | Unit, mocked-integration, real-integration (Dockerised Postgres/Redis), and E2E. respx for mocking external HTTP APIs. |
| Code quality | ruff (lint+format), mypy (strict), pre-commit | Standard modern Python toolchain. |
| Package manager | uv | Fast, reproducible installs; `pyproject.toml` is canonical. |
| MCP server | Python MCP SDK | standards.md notes regulatory-intelligence platforms (Obsidian) expose data via MCP; an AI-native RCM should expose obligations/regulations to agentic toolchains. |
| Standards output | OpenAPI 3.1, OSCAL JSON, SARIF-style not applicable | Publish own API as OpenAPI 3.1; export control mappings as NIST OSCAL JSON (standards.md) for audit interoperability. |

### Project Structure

```
regulatory-change-management/
├── pyproject.toml
├── uv.lock
├── README.md
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── alembic.ini
├── migrations/
│   └── versions/
├── src/
│   └── rcm/
│       ├── __init__.py
│       ├── main.py                      # FastAPI app factory, router wiring
│       ├── config.py                    # Pydantic Settings (env-driven)
│       ├── db/
│       │   ├── session.py               # async engine, session maker
│       │   ├── base.py                  # declarative base, mixins (UUID, timestamps)
│       │   └── rls.py                    # row-level-security helpers
│       ├── models/                       # SQLAlchemy ORM models
│       │   ├── reference.py              # jurisdictions, bodies, topics, industries
│       │   ├── regulation.py
│       │   ├── obligation.py
│       │   ├── org.py                    # organisations, business_units, users
│       │   ├── control.py                # frameworks, controls, policies, mappings
│       │   ├── assessment.py             # impact assessments, questions, responses
│       │   ├── workflow.py               # templates, stages, instances, completions
│       │   ├── task.py                   # remediation tasks, comments, attachments
│       │   ├── audit.py                  # audit_log (partitioned), snapshots, notifications
│       │   ├── horizon.py                # horizon scan alerts
│       │   └── integration.py            # content_sources, external_integrations
│       ├── schemas/                      # Pydantic request/response models
│       ├── api/
│       │   ├── deps.py                   # auth, db session, tenant context deps
│       │   ├── v1/
│       │   │   ├── router.py
│       │   │   ├── regulations.py
│       │   │   ├── obligations.py
│       │   │   ├── assessments.py
│       │   │   ├── tasks.py
│       │   │   ├── controls.py
│       │   │   ├── dashboards.py
│       │   │   ├── horizon.py
│       │   │   ├── sources.py
│       │   │   └── auth.py
│       ├── services/                     # business logic (no HTTP/DB-session coupling)
│       │   ├── ingestion.py
│       │   ├── extraction.py             # LLM obligation extraction
│       │   ├── classification.py
│       │   ├── impact.py                 # AI impact scoring
│       │   ├── mapping.py                # obligation→control/policy + semantic search
│       │   ├── workflow_engine.py
│       │   ├── tasks_service.py
│       │   ├── escalation.py
│       │   ├── snapshots.py
│       │   └── qa.py                      # NL regulatory Q&A (RAG)
│       ├── ingestion/                    # source adapters
│       │   ├── base.py                   # SourceAdapter protocol + RawRegulation dataclass
│       │   ├── federal_register.py
│       │   ├── regulations_gov.py
│       │   ├── eur_lex.py
│       │   ├── sec_edgar.py
│       │   └── rss_atom.py                # generic RFC 4287 Atom / RSS adapter
│       ├── integrations/                 # outbound connectors
│       │   ├── base.py
│       │   ├── jira.py
│       │   ├── servicenow.py
│       │   └── notifications.py          # email/Teams/Slack
│       ├── llm/
│       │   ├── client.py                 # LLMClient protocol
│       │   ├── anthropic_client.py
│       │   ├── openai_client.py
│       │   ├── embeddings.py
│       │   └── prompts.py                # versioned prompt templates
│       ├── workers/
│       │   ├── celery_app.py
│       │   ├── beat_schedule.py
│       │   └── tasks.py                   # celery task definitions
│       ├── mcp/
│       │   └── server.py                  # MCP server exposing regulations/obligations
│       ├── export/
│       │   └── oscal.py                   # NIST OSCAL JSON export
│       └── audit.py                       # audit-log write helper (transactional)
├── tests/
│   ├── conftest.py                        # fixtures: db, client, factories
│   ├── factories.py                       # factory_boy / fixture builders
│   ├── fixtures/                          # committed sample feeds, regulatory texts
│   │   ├── federal_register_sample.json
│   │   ├── eur_lex_dora.html
│   │   └── atom_feed_sample.xml
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── frontend/
    ├── package.json
    ├── app/                               # Next.js App Router
    ├── components/
    └── lib/api-client.ts                  # generated from OpenAPI spec
```

---

## Phase 1: Foundation & Project Scaffolding

### Purpose
Establish the runnable skeleton: configuration, database connectivity, migrations, the FastAPI app, Docker composition, and CI quality gates. After this phase the application boots, connects to PostgreSQL and Redis, serves a health endpoint, and an empty migration chain runs cleanly. Everything later builds additively on this skeleton.

### Tasks

#### 1.1 — Project bootstrap and tooling

**What**: Initialise the Python project, dependency management, linting, typing, and pre-commit hooks.

**Design**:
- `pyproject.toml` with project metadata, dependencies (`fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic`, `pydantic-settings`, `celery[redis]`, `redis`, `authlib`, `python-jose`, `httpx`, `boto3`, `pgvector`), and dev deps (`pytest`, `pytest-asyncio`, `httpx`, `respx`, `testcontainers`, `ruff`, `mypy`, `factory-boy`, `pre-commit`).
- `ruff` config: line length 100, target py312, enable `E,F,I,UP,B,ASYNC`.
- `mypy` config: `strict = true`, `plugins = ["pydantic.mypy"]`.
- `src/rcm/config.py` — Pydantic `Settings`:
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="RCM_", env_file=".env")
    database_url: PostgresDsn
    redis_url: RedisDsn
    secret_key: str
    environment: Literal["dev", "staging", "prod"] = "dev"
    llm_provider: Literal["anthropic", "openai", "local"] = "anthropic"
    anthropic_api_key: SecretStr | None = None
    openai_api_key: SecretStr | None = None
    embedding_model: str = "text-embedding-3-large"
    embedding_dim: int = 1536
    s3_endpoint_url: str | None = None
    s3_bucket: str = "rcm-evidence"
    cors_origins: list[str] = ["http://localhost:3000"]
```

**Testing**:
- `Unit: Settings loads from env vars with RCM_ prefix → fields populated`
- `Unit: missing required DATABASE_URL → ValidationError mentioning database_url`
- `Unit: default llm_provider is "anthropic" when unset`
- `CI: ruff check + mypy strict pass on empty src tree`

#### 1.2 — Database session, base model, and Docker composition

**What**: Async SQLAlchemy engine/session, declarative base with shared mixins, and a docker-compose stack.

**Design**:
- `db/session.py`: `create_async_engine(settings.database_url, pool_size=10, pool_pre_ping=True)`; `async_sessionmaker`; `get_session()` async generator dependency.
- `db/base.py`: `Base = DeclarativeBase`; mixins:
```python
class UUIDMixin:
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)

class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())
```
- `docker-compose.yml` services: `api`, `worker` (celery), `beat` (celery beat), `db` (postgres:16 with `pgvector/pgvector:pg16` image), `redis:7`, `minio`, `frontend`. Healthchecks on db/redis.
- `Dockerfile`: multi-stage, `uv` install, non-root user.

**Testing**:
- `Integration (real, testcontainers): engine connects to Postgres, SELECT 1 returns 1`
- `Integration: pgvector extension creatable (CREATE EXTENSION vector)`
- `E2E: docker-compose up → db and redis healthchecks pass`

#### 1.3 — FastAPI app factory, health endpoint, Alembic baseline

**What**: App factory wiring, `/healthz` and `/readyz`, and an initialised Alembic migration chain.

**Design**:
- `main.py`: `create_app() -> FastAPI`; mounts `/api/v1` router; CORS middleware from settings; exception handlers mapping domain errors to RFC 9457 problem+json.
- `GET /healthz` → `{"status":"ok"}` (liveness, no deps).
- `GET /readyz` → checks DB + Redis, returns 503 if either down.
- `alembic init migrations`; configure `env.py` to use async engine and import `Base.metadata`; first empty revision.
- OpenAPI: ensure `app.openapi()` emits 3.1 (`openapi_version="3.1.0"`).

**Testing**:
- `Unit: GET /healthz → 200, {"status":"ok"}`
- `Integration (mocked deps): GET /readyz with DB up, Redis up → 200`
- `Integration: GET /readyz with Redis down → 503, detail names redis`
- `Unit: GET /openapi.json → openapi field == "3.1.0"`
- `Integration: alembic upgrade head on empty DB → succeeds`

---

## Phase 2: Core Domain Data Model & Migrations

### Purpose
Implement the full hybrid relational+JSONB schema as SQLAlchemy models and Alembic migrations: reference data, organisations/users, regulations, obligations, controls/policies, mappings, assessments, workflows, tasks, audit log, horizon alerts, and integration config. This is the data backbone every other phase reads and writes. No business logic yet — just the persisted shapes and their constraints.

### Tasks

#### 2.1 — Reference and tenancy models

**What**: Jurisdictions, regulatory bodies, topics, industries, organisations, business units, users.

**Design** (relational core from suggestion 1; verbatim column intent):
- `jurisdictions(id, parent_id→self, code UNIQUE, name, jurisdiction_type, iso_country_code, iso_subdivision, timezone, language_codes TEXT[], is_active, ts)` — self-referential hierarchy.
- `regulatory_bodies(id, jurisdiction_id→jurisdictions, name, abbreviation, body_type, website_url, feed_url, api_endpoint, content_license, is_active, ts)`.
- `regulatory_topics(id, parent_id→self, code UNIQUE, name, description, is_active)`.
- `industry_verticals(id, code UNIQUE, name, description, naics_codes TEXT[], is_active)`.
- `organisations(id, name, slug UNIQUE, industry_id→industry_verticals, subscription_tier, settings JSONB, is_active, ts)`.
- `business_units(id, organisation_id→organisations CASCADE, parent_id→self, name, code, description, is_active, ts)`.
- `users(id, organisation_id→organisations, email, display_name, job_title, business_unit_id→business_units, role ENUM('admin','compliance_officer','business_owner','reviewer','viewer'), password_hash, is_active, last_login_at, ts, UNIQUE(organisation_id,email))`.

**Testing**:
- `Unit: jurisdiction self-FK allows null parent (root) and valid parent (child)`
- `Integration: insert org + business_unit + user, query user.organisation → correct`
- `Integration: duplicate (org_id, email) user → IntegrityError`
- `Integration: invalid role enum value → DataError`

#### 2.2 — Regulation and obligation models with JSONB + vectors

**What**: Regulations, regulation↔jurisdiction/topic/industry join tables, regulation versions, obligations, obligation dependencies.

**Design**:
- `regulations` — typed columns: `id, regulatory_body_id, external_id, title, short_title, regulation_type, status, summary, full_text, full_text_url, publication_date, effective_date, expiry_date, comment_period_end, source_feed, source_language, urgency, supersedes_id→self, parent_regulation_id→self, search_vector TSVECTOR, embedding VECTOR(1536), ts, ingested_at, ingested_by`. **Plus** `source_metadata JSONB DEFAULT '{}'` for jurisdiction-specific fields (docket number, CELEX/ELI, transposition deadline) per suggestion 3.
- JSONB CHECK example: `CHECK (jsonb_typeof(source_metadata) = 'object')`.
- GIN index on `source_metadata`; GIN on `search_vector`; ivfflat on `embedding`.
- Trigger `update_regulation_search_vector()` (from suggestion 1) maintaining weighted tsvector on title/short_title/summary/full_text.
- Join tables: `regulation_jurisdictions`, `regulation_topics(relevance_score NUMERIC(3,2))`, `regulation_industries`.
- `regulation_versions(id, regulation_id CASCADE, version_number, change_type, change_summary, full_text_diff, effective_date, publication_date, source_url, UNIQUE(regulation_id,version_number))`.
- `obligations` — typed columns from suggestion 1 (`obligation_code, title, description, obligation_type, source_text, source_section, status, priority, compliance_deadline, recurring_frequency, next_due_date, extraction_method, ai_confidence_score, embedding VECTOR(1536)`) **plus** `attributes JSONB DEFAULT '{}'` for type-specific fields (GDPR lawful basis, SOX control objective), and `extraction_payload JSONB` for raw LLM output (reasoning traces, alternatives).
- `obligation_dependencies(parent_obligation_id, child_obligation_id, dependency_type, notes, PK(parent,child), CHECK parent≠child)`.

**Testing**:
- `Integration: insert regulation with source_metadata JSONB → round-trips`
- `Integration: search_vector trigger populates on insert (title-only regulation searchable)`
- `Integration: source_metadata = '[]' (array) → CHECK violation`
- `Integration: obligation embedding stored as 1536-dim vector, cosine query returns it`
- `Integration: obligation_dependency self-link (parent==child) → CHECK violation`

#### 2.3 — Control framework, policy, and traceability mapping models

**What**: Control frameworks, controls, policies, and the obligation↔control / obligation↔policy / control↔policy mapping tables.

**Design** (from suggestion 1, §4–5):
- `control_frameworks(id, organisation_id NULLABLE, name, version, framework_type, source_standard, description, is_active, ts)` — `source_standard` values include `'nist_csf_2.0','iso_27001_2022','nist_sp_800_53_r5','soc2'` (standards.md frameworks).
- `controls(id, framework_id CASCADE, parent_id→self, control_code, title, description, control_type, implementation_status, owner_user_id→users, testing_frequency, last_tested_at, is_active, ts, UNIQUE(framework_id,control_code))`.
- `policies(id, organisation_id CASCADE, title, policy_code, version, status, summary, content, document_url, owner_user_id, approver_user_id, approved_at, effective_date, review_date, ts)`.
- `obligation_control_mappings(id, obligation_id CASCADE, control_id CASCADE, organisation_id, mapping_status, coverage_assessment ENUM('full','partial','gap','not_applicable','unknown'), notes, mapped_by, confirmed_by, confirmed_at, ts, UNIQUE(obligation_id,control_id,organisation_id))`.
- `obligation_policy_mappings` and `control_policy_mappings` analogous.

**Testing**:
- `Integration: map obligation→control with coverage='gap' → persists`
- `Integration: duplicate (obligation,control,org) mapping → IntegrityError`
- `Integration: deleting control cascades its obligation_control_mappings`
- `Unit: coverage_assessment outside enum → rejected`

#### 2.4 — Assessment, workflow, task, audit, horizon, integration models

**What**: Remaining tables: impact assessments + questionnaire, workflow engine tables, remediation tasks + comments/attachments, partitioned audit log, compliance snapshots, notifications, horizon scan alerts, content sources, external integrations.

**Design**:
- `impact_assessments` (suggestion 1 §6): `regulation_id, organisation_id, assessment_code, title, status, priority, overall_impact, ai_impact_score NUMERIC(5,2), ai_impact_summary, human_summary, estimated_effort_hours, estimated_cost, currency_code, due_date, assigned_to, reviewed_by, approved_by, approved_at, UNIQUE(regulation_id,organisation_id,assessment_code)` plus `ai_scoring_factors JSONB`.
- `impact_assessment_questions(... question_type, category, display_order, is_required ...)`, `impact_assessment_responses(... response_value, response_score, UNIQUE(assessment,question,respondent))`, `impact_assessment_business_units(... impact_level ...)`.
- `workflow_templates`, `workflow_stages(stage_order, stage_type, assignee_role, sla_hours, auto_escalate, escalation_user_id, UNIQUE(template,stage_order))`, `workflow_instances(entity_type, entity_id polymorphic, current_stage_id, status)`, `workflow_step_completions(action_taken, comments)`.
- `remediation_tasks` (suggestion 1 §7) with `external_ticket_id/url`, `escalation_count`, `last_escalated_at`; `task_comments`; `task_attachments(storage_path, file_size_bytes, content_type)`.
- `audit_log` — **append-only, partitioned by RANGE(created_at)** monthly: `id BIGSERIAL, organisation_id, user_id NULLABLE, action, entity_type, entity_id, old_values JSONB, new_values JSONB, ip_address INET, user_agent, metadata JSONB, created_at`. No `UPDATE`/`DELETE` permitted (enforced by a rule/trigger that raises on UPDATE/DELETE). A management command creates next-month partitions.
- `compliance_snapshots`, `notifications`, `horizon_scan_alerts`, `content_sources(source_type, provider, endpoint_url, auth_method, auth_credentials_ref, poll_frequency_minutes, jurisdictions UUID[], last_polled_at, last_success_at, error_count, is_active)`, `external_integrations(integration_type, sync_direction, configuration JSONB)`.

**Testing**:
- `Integration: insert audit_log row into correct monthly partition by created_at`
- `Integration: UPDATE audit_log row → raises (immutability trigger)`
- `Integration: workflow_instance with current_stage_id → loads stage`
- `Integration: remediation_task with external_ticket_id indexed lookup → found`
- `Integration: content_source.jurisdictions UUID[] round-trips`

---

## Phase 3: Authentication, Authorisation & Audit Spine

### Purpose
Secure the API and make every state change auditable. Implements OAuth 2.0 / OIDC bearer auth, role-based access control, tenant scoping via row-level security, and the transactional audit-log write helper. After this phase every endpoint can require a role and an org context, and every significant write produces an immutable audit entry — the foundation for the examination-ready trail required by ISO 37301 and addressed in standards.md.

### Tasks

#### 3.1 — Auth: token issuance, OIDC, and password login

**What**: JWT bearer auth with local password login (MVP) and OIDC code flow (enterprise SSO).

**Design**:
- `POST /api/v1/auth/login` → `{email, password}` → `{access_token, refresh_token, token_type:"bearer", expires_in}`. Passwords hashed with `argon2`.
- `POST /api/v1/auth/refresh` → rotate refresh token.
- OIDC: `GET /api/v1/auth/oidc/login` → redirect to IdP; `GET /api/v1/auth/oidc/callback` → exchange code (Authlib), match/provision user by email + `organisation` claim mapping. Conforms to OpenID Connect 1.0 (standards.md).
- JWT claims: `sub` (user_id), `org` (organisation_id), `role`, `exp`, `iss`, `aud`. Signed with `secret_key` (HS256) for self-host; RS256 with JWKS for SSO.
- `api/deps.py`: `get_current_user()` decodes/validates token; `require_role(*roles)` dependency factory; `get_tenant_id()` extracts org.

**Testing**:
- `Unit: valid password login → 200, decodable JWT with correct sub/org/role`
- `Unit: wrong password → 401, no token`
- `Integration (mocked IdP, respx): OIDC callback with valid code → user provisioned, token issued`
- `Unit: expired token → 401`
- `Unit: require_role("admin") with viewer token → 403`

#### 3.2 — Row-level security and tenant scoping

**What**: Enforce per-organisation data isolation at the DB layer.

**Design**:
- Enable RLS on all org-scoped tables; policy `USING (organisation_id = current_setting('rcm.org_id')::uuid)`.
- Session dependency sets `SET LOCAL rcm.org_id = :org` per request transaction from the JWT `org` claim.
- Global/reference tables (jurisdictions, regulations, controls with NULL org) bypass RLS or use `org IS NULL OR org = current`.
- `addresses OWASP API Security Top 10 A01 (Broken Object Level Authorization)`.

**Testing**:
- `Integration: user in org A queries obligations → only org-A org-scoped rows returned`
- `Integration: user in org A requests org-B assessment by id → 404 (not 403, no existence leak)`
- `Integration: global regulation visible to all orgs`

#### 3.3 — Transactional audit-log writer

**What**: A helper that records every mutating action into `audit_log` within the same transaction as the change.

**Design**:
- `audit.py`: `async def record(session, *, action: str, entity_type: str, entity_id: UUID, old: dict|None, new: dict|None, user_id, org_id, request)`. Captures `ip_address`/`user_agent` from request.
- Invoked by service-layer write methods (not endpoints) so it cannot be bypassed.
- `action` taxonomy: `<entity>.<verb>` e.g. `obligation.created`, `assessment.approved`, `task.completed`.
- Commits atomically with the business write; if the business write rolls back, the audit row rolls back too (consistency over the suggestion-2 "audit by construction" goal).

**Testing**:
- `Unit: record() builds row with correct action/entity_type and JSON diff`
- `Integration: creating an obligation writes obligation.created audit row in same tx`
- `Integration: business write failure → audit row absent (rollback)`
- `Integration: audit row immutable (UPDATE raises)`

---

## Phase 4: Regulatory Content Ingestion (Core Value — Part 1)

### Purpose
Bring real regulatory content into the system from free government open-data APIs. This is the first half of the product's heart: without a live feed, there is nothing to extract obligations from. Implements a pluggable source-adapter framework, concrete adapters for the free US sources (Federal Register, Regulations.gov, SEC EDGAR) and a generic RSS/Atom adapter (RFC 4287), de-duplication, and scheduled polling via Celery Beat.

### Tasks

#### 4.1 — Source adapter framework and `RawRegulation` contract

**What**: A protocol all ingestion adapters implement, plus the normalised intermediate representation.

**Design**:
```python
@dataclass
class RawRegulation:
    source: str                       # 'federal_register'
    external_id: str
    title: str
    short_title: str | None
    regulation_type: str              # 'proposed_rule','final_rule','notice','directive'
    summary: str | None
    full_text: str | None
    full_text_url: str | None
    publication_date: date | None
    effective_date: date | None
    comment_period_end: date | None
    source_language: str = "en"
    jurisdiction_codes: list[str] = field(default_factory=list)
    regulatory_body_code: str | None = None
    source_metadata: dict = field(default_factory=dict)  # docket, CELEX, ELI...

class SourceAdapter(Protocol):
    source_name: str
    async def fetch_since(self, since: datetime, *, limit: int) -> AsyncIterator[RawRegulation]: ...
```
- Adapters honour each API's rate limit (SEC EDGAR 10 req/s; descriptive `User-Agent` per SEC policy).
- `services/ingestion.py: persist(raw) -> Regulation` upserts on `(source_feed, external_id)`; if existing with changed effective_date → create `regulation_version` + `regulation.amended` audit action.

**Testing**:
- `Unit: persist() new RawRegulation → inserts regulation + regulation_jurisdictions`
- `Unit: persist() existing external_id, changed effective_date → creates regulation_version`
- `Unit: persist() identical content → no-op (idempotent)`

#### 4.2 — Federal Register, Regulations.gov, SEC EDGAR adapters

**What**: Concrete adapters for the three free US sources documented in standards.md.

**Design**:
- `federal_register.py`: `GET https://www.federalregister.gov/api/v1/documents.json?conditions[publication_date][gte]=…&per_page=…`; map `document_number`→external_id, `type`→regulation_type, `agencies`→regulatory_body, `dates` → effective/comment dates; `source_metadata` holds `docket_ids`, `cfr_references`. No auth.
- `regulations_gov.py`: `GET https://api.regulations.gov/v4/documents` with `X-Api-Key`; supports comment-period tracking.
- `sec_edgar.py`: `https://www.sec.gov/cgi-bin/browse-edgar` + `data.sec.gov` submissions JSON; relevant for XBRL reporting-obligation metadata (standards.md).
- All use `httpx.AsyncClient` with retry/backoff and per-source rate limiting (`asyncio` semaphore + token bucket).

**Testing**:
- `Unit (respx, fixture federal_register_sample.json): adapter yields RawRegulation list with mapped fields`
- `Unit: Federal Register doc with empty effective date → effective_date None, not crash`
- `Unit: Regulations.gov adapter sends X-Api-Key header`
- `Integration (real, opt-in via env, marked slow): Federal Register fetch_since(yesterday) returns ≥0 items`

#### 4.3 — Generic RSS/Atom adapter and scheduled polling

**What**: A generic feed adapter (RFC 4287) plus Celery Beat scheduling driven by `content_sources.poll_frequency_minutes`.

**Design**:
- `rss_atom.py`: parse with `feedparser`; map entry→RawRegulation; supports RFC 4685 threading (parent/child update chains) by reading `thr:in-reply-to`.
- `workers/tasks.py: poll_source(source_id)` — loads `content_sources` row, picks adapter by `source_type/provider`, calls `fetch_since(last_polled_at)`, persists, updates `last_polled_at/last_success_at/error_count`.
- `beat_schedule.py`: dynamic schedule — a `dispatch_due_sources()` beat task (every minute) enqueues `poll_source` for sources whose `last_polled_at + poll_frequency_minutes < now`.
- Errors increment `error_count`; after N failures, set `is_active=false` and emit notification.

**Testing**:
- `Unit (fixture atom_feed_sample.xml): rss_atom adapter yields entries`
- `Unit: threaded entry links child to parent regulation`
- `Integration (real Redis/db): dispatch_due_sources enqueues only overdue sources`
- `Integration: poll_source failure increments error_count, sets source inactive after threshold`

---

## Phase 5: AI Obligation Extraction & Classification (Core Value — Part 2)

### Purpose
The defining AI-native capability: turn dense regulatory text into structured, reviewable obligation records, and auto-classify regulations by topic/industry/urgency. This is the differentiator called out in research.md and features.md (LLM-powered obligation extraction). After this phase, ingesting a regulation automatically yields draft obligations and embeddings, ready for human review and semantic search.

### Tasks

#### 5.1 — LLM client abstraction and embeddings

**What**: Provider-agnostic LLM and embedding clients.

**Design**:
```python
class LLMClient(Protocol):
    async def complete_json(self, *, system: str, user: str,
                            schema: dict, max_tokens: int = 4096) -> dict: ...

class EmbeddingClient(Protocol):
    async def embed(self, texts: list[str]) -> list[list[float]]: ...  # 1536-dim
```
- `anthropic_client.py`, `openai_client.py` selected by `settings.llm_provider`; `local` uses sentence-transformers for embeddings + a local model stub for completion (air-gapped self-host).
- `complete_json` enforces structured output via tool/JSON mode and validates against the provided JSON Schema; retries once on schema-invalid output.
- Built-in cost/latency logging; prompt-cache friendly (stable system prompt prefix).

**Testing**:
- `Unit (mocked SDK): complete_json returns parsed dict matching schema`
- `Unit: provider returns invalid JSON → one retry → still invalid → raises ExtractionError`
- `Unit: embed() returns vectors of length == embedding_dim`

#### 5.2 — Obligation extraction service and prompt

**What**: Extract discrete obligations from a regulation's text.

**Design**:
- `llm/prompts.py` versioned template `OBLIGATION_EXTRACTION_V1`:
  - System: "You are a regulatory compliance analyst. Extract every discrete, actionable obligation from the regulatory text. An obligation is a requirement, prohibition, disclosure, reporting duty, or record-keeping duty imposed on a regulated entity. Return JSON only."
  - User: interpolates title, jurisdiction, full_text (chunked if > context window; merge by `source_section`).
  - Output schema (validated): array of `{obligation_code, title, description, obligation_type, source_text, source_section, compliance_deadline?, recurring_frequency?, priority, confidence}`.
- `services/extraction.py: extract(regulation) -> list[Obligation]`: chunks long text, calls `complete_json`, persists obligations with `extraction_method='ai_extracted'`, `ai_confidence_score`, raw output in `extraction_payload`, `status='draft'`; generates obligation embeddings; writes `obligation.extracted` audit rows.
- Triggered automatically post-ingestion via Celery task `extract_obligations(regulation_id)`.

**Testing**:
- `Unit (mocked LLM, fixture eur_lex_dora.html text): extract → ≥1 obligation with code/type/source_section`
- `Unit: low confidence (<0.5) obligation flagged status='draft' for review`
- `Unit: text exceeding context window chunked, obligations merged without duplicate codes`
- `Integration: extraction writes obligation.extracted audit entries`

#### 5.3 — Regulation classification

**What**: Auto-assign topics, industries, and urgency to ingested regulations.

**Design**:
- Prompt `CLASSIFICATION_V1` returns `{topics:[{code,relevance_score}], industries:[code], urgency}` constrained to the existing `regulatory_topics`/`industry_verticals` taxonomies (passed in the prompt).
- `services/classification.py: classify(regulation)` populates `regulation_topics`/`regulation_industries`, sets `urgency`, records `regulation.classified` audit action.
- Runs as Celery task after ingestion, before extraction notification.

**Testing**:
- `Unit (mocked LLM): classify DORA text → topic 'operational_resilience', industry 'fin_services', urgency 'high'`
- `Unit: LLM returns unknown topic code → dropped, logged, valid ones kept`
- `Unit: relevance_score outside 0–1 → clamped`

---

## Phase 6: Obligation Register, Mapping & Semantic Search

### Purpose
Expose and operationalise obligations: a reviewable register API, human review of AI extractions, bi-directional traceability mapping obligations to controls and policies, and pgvector-powered semantic similarity search ("how does this new regulation relate to obligations we already track?"). After this phase, compliance officers can curate the obligation register and trace requirements to their controls — the table-stakes obligation-management feature plus the AI semantic-search differentiator.

### Tasks

#### 6.1 — Obligation register and review API

**What**: CRUD + review endpoints for obligations.

**Design**:
- `GET /api/v1/obligations` — filter by `regulation_id, status, priority, type, deadline_before, q (full-text)`, paginated.
- `GET /api/v1/obligations/{id}`; `POST` (manual create); `PATCH` (edit).
- `POST /api/v1/obligations/{id}/review` → `{outcome:'confirmed'|'modified'|'rejected', modifications?, notes}`; transitions `draft→active` or `→retired`; records `obligation.reviewed` audit (modelled on suggestion-2 event payload). Requires `compliance_officer`/`reviewer` role.
- Response schema includes joined `regulation_title`, `jurisdiction_names`, mapping counts.

**Testing**:
- `Integration: GET /obligations?status=draft → only draft rows for tenant`
- `Integration: review confirmed → status active, audit row obligation.reviewed`
- `Integration: review by viewer role → 403`
- `Unit: full-text q matches obligation title via tsvector`

#### 6.2 — Obligation→control / →policy mapping API and gap view

**What**: Manage traceability mappings and surface coverage gaps.

**Design**:
- `POST /api/v1/obligations/{id}/controls` → create mapping `{control_id, coverage_assessment, notes}`.
- `PATCH .../controls/{mapping_id}` → confirm/reject (`mapping_status`).
- Analogous policy mapping endpoints.
- `GET /api/v1/obligations/{id}/traceability` → full chain: obligation → controls (+coverage) → policies → business units.
- `GET /api/v1/dashboards/gaps` → obligations with `coverage_assessment IN ('gap','partial')` or no mapping.

**Testing**:
- `Integration: map obligation→control coverage='gap' → appears in /gaps`
- `Integration: confirm mapping → mapping_status='confirmed', confirmed_by set`
- `Integration: traceability returns full chain for a fully-mapped obligation`

#### 6.3 — Semantic similarity search

**What**: Find obligations/regulations semantically related to a query or to a given obligation.

**Design**:
- `GET /api/v1/obligations/search/semantic?q=…&k=10` → embeds query, runs pgvector `ORDER BY embedding <=> :q LIMIT k`, returns ranked obligations with cosine distance.
- `GET /api/v1/obligations/{id}/similar?k=10` → nearest obligations to that obligation's embedding (excludes self), used when ingesting a new regulation to surface related existing obligations.
- Hybrid option: combine tsvector rank + vector distance (weighted) behind `mode=hybrid`.

**Testing**:
- `Integration (real db, pgvector): two near-duplicate obligations → /similar returns the other first`
- `Unit: semantic search embeds query exactly once (mock embed call count == 1)`
- `Integration: k=5 returns ≤5 results ordered by ascending distance`

---

## Phase 7: Impact Assessment Workflows & AI Scoring

### Purpose
Route each material regulatory change through a structured, configurable evaluation: an AI-generated impact score and narrative before human review (a research.md differentiator), a questionnaire distributed to business-unit owners, and a multi-stage approval workflow matching the organisation's governance model. After this phase a new regulation can flow from ingestion through assessment to an approved decision with full workflow history.

### Tasks

#### 7.1 — Configurable workflow engine

**What**: A generic state machine driving assessments (and reusable for policy/obligation review).

**Design**:
- `services/workflow_engine.py`: `start(template_id, entity_type, entity_id) -> WorkflowInstance`; `advance(instance_id, user, action, comments)`; transitions follow `workflow_stages.stage_order`.
- Actions: `approved` (→ next stage or complete), `rejected` (→ terminal or back to `returned_to_stage`), `returned`, `escalated`.
- On stage entry: notify `assignee_role` holders; start SLA timer (`sla_hours`); if `auto_escalate` and SLA breached, escalate to `escalation_user_id`.
- Each transition writes `workflow_step_completions` + audit + notification, atomically.
- State machine states for an assessment: `pending → in_progress → under_review → approved | rejected → closed`.

**Testing**:
- `Unit: advance through 3-stage template approves at each → instance status 'completed'`
- `Unit: reject at stage 2 with returned_to_stage=1 → current_stage back to 1`
- `Integration: SLA breach with auto_escalate → escalation notification to escalation_user`
- `Integration: advance by user lacking assignee_role → 403`

#### 7.2 — Impact assessment lifecycle and AI scoring

**What**: Create assessments (auto on high-urgency ingestion), AI-score them, and manage the record.

**Design**:
- `POST /api/v1/assessments` `{regulation_id, title, workflow_template_id, assigned_to, due_date}` → creates `impact_assessments` (status `pending`), starts workflow, enqueues AI scoring.
- `services/impact.py: ai_score(assessment)` — prompt `IMPACT_SCORING_V1` returns `{ai_impact_score 0-100, overall_impact, affected_business_units, scoring_factors:{operational,financial,reputational,deadline_urgency}, summary}`; persisted into `ai_impact_score`, `ai_scoring_factors` JSONB, `ai_impact_summary`; audit `assessment.ai_scored`.
- Auto-trigger: post-classification, if `urgency IN ('critical','high')`, auto-create a pending assessment per org subscribed to the regulation's jurisdiction/industry.
- `GET/PATCH /api/v1/assessments/{id}`; `POST /api/v1/assessments/{id}/decision` delegates to workflow `advance`.

**Testing**:
- `Integration: create assessment → workflow instance started, AI-score task enqueued`
- `Unit (mocked LLM): ai_score → score in 0-100, scoring_factors populated`
- `Integration: high-urgency regulation auto-creates pending assessment for subscribed org`
- `Integration: approve via decision endpoint → assessment status approved, audit assessment.approved`

#### 7.3 — Questionnaire distribution and responses

**What**: Configurable impact questionnaires routed to business-unit owners.

**Design**:
- `GET /api/v1/assessments/{id}/questionnaire` → questions (org template or global) ordered by `display_order`.
- `POST /api/v1/assessments/{id}/responses` `{responses:[{question_id, response_value, response_score, notes}]}` by a business owner; aggregates per-business-unit score; sets `impact_assessment_business_units.impact_level`.
- Question types: `yes_no, scale_1_5, free_text, multi_select`; `is_required` enforced.
- Records `assessment.questionnaire_completed` audit.

**Testing**:
- `Integration: submit responses for all required questions → 200, aggregate score computed`
- `Unit: missing required question response → 422 listing missing question_id`
- `Integration: business owner of unit A submits → impact_assessment_business_units row for unit A`

---

## Phase 8: Remediation Task Management & External Integrations

### Purpose
Close the loop from assessment to action. Tasks route remediation work to owners with deadlines and escalation, and sync to the ticketing systems compliance teams already use (Jira, ServiceNow — features.md v1.1). After this phase an approved assessment generates trackable, escalating, externally-synced tasks, and obligations can be marked compliant with evidence.

### Tasks

#### 8.1 — Remediation task API and lifecycle

**What**: CRUD, assignment, comments, attachments, and status transitions for tasks.

**Design**:
- `POST /api/v1/tasks` `{assessment_id?, obligation_id?, title, description, task_type, priority, assigned_to, due_date}`.
- `PATCH /api/v1/tasks/{id}` status transitions: `open → in_progress → (blocked|under_review) → completed | cancelled`.
- `POST /api/v1/tasks/{id}/comments`; `POST /api/v1/tasks/{id}/attachments` (multipart → S3/MinIO, stores `storage_path`).
- `POST /api/v1/tasks/{id}/complete` `{actual_hours, completion_notes, evidence_attachment_ids}` → status completed; if all tasks for an obligation completed, optionally raise `obligation.compliance_achieved`.
- Audit on every transition (`task.created/assigned/status_changed/completed`).

**Testing**:
- `Integration: create task → task.created audit, status open`
- `Integration: complete last task for obligation → obligation compliance_achieved recorded`
- `Integration: upload attachment → stored in MinIO, attachment row with storage_path`
- `Unit: illegal transition (completed → open) → 422`

#### 8.2 — Escalation engine and deadline sweeps

**What**: Automatic escalation and reminders for overdue/at-risk tasks and assessments.

**Design**:
- Celery Beat `sweep_deadlines()` (hourly): finds tasks `due_date < now AND status NOT IN ('completed','cancelled')`; increments `escalation_count`, sets `last_escalated_at`, notifies assignee + manager; emits `task.escalated` audit.
- Reminder at `due_date - 48h` (notification only). Configurable per org via `organisations.settings`.

**Testing**:
- `Integration: overdue task → sweep increments escalation_count, notification created`
- `Integration: task due in 36h → reminder notification, no escalation`
- `Integration: completed task → sweep ignores it`

#### 8.3 — Jira and ServiceNow connectors

**What**: Push tasks to external ticketing and reflect status back.

**Design**:
- `integrations/base.py: TicketConnector` protocol: `create_ticket(task) -> external_id/url`, `sync_status(task)`.
- `jira.py`: REST v3, basic/OAuth from `external_integrations.auth_credentials_ref` (secrets ref, never stored plaintext); maps task → issue (project from `configuration` JSONB).
- `servicenow.py`: posts to GRC Compliance Integrator endpoint `{{instance}}/api/sn_grc_cim/...` (standards.md) or Table API; OAuth 2.0.
- On task create (if integration active): enqueue `sync_task_external(task_id)`; store `external_ticket_id/url`; audit `task.external_synced`.
- Inbound webhook `POST /api/v1/integrations/{type}/webhook` updates task status from external system (signature-verified).

**Testing**:
- `Unit (respx): jira create_ticket → returns issue key, task.external_ticket_id set`
- `Integration: inbound webhook valid signature → task status updated`
- `Integration: inbound webhook bad signature → 401, no change`
- `Unit: integration inactive → no external sync attempted`

---

## Phase 9: Dashboards, Reporting, Horizon Scanning & Compliance Snapshots

### Purpose
Deliver the management-facing surface: a compliance heat map across the regulatory universe, the regulatory change feed, horizon-scanning alerts for proposed rules, daily compliance snapshots for trend reporting, and board-ready report export. After this phase leaders can see compliance posture by jurisdiction/topic and prepare for upcoming obligations before they bind.

### Tasks

#### 9.1 — Compliance snapshots and dashboard metrics

**What**: Pre-computed compliance metrics for fast dashboards.

**Design**:
- Celery Beat `compute_snapshots()` (daily per org): aggregates obligation compliance status, open/overdue tasks, per-jurisdiction/topic breakdown into `compliance_snapshots` (with JSONB breakdowns).
- `GET /api/v1/dashboards/overview?org` → latest snapshot + deltas.
- `GET /api/v1/dashboards/heatmap?dimension=jurisdiction|topic` → matrix of compliance_pct per cell (the obligation heat map from features.md).
- `GET /api/v1/dashboards/trend?metric=compliance_pct&from&to` → snapshot history series.

**Testing**:
- `Integration: compute_snapshots writes a row with correct compliant/non_compliant counts`
- `Integration: heatmap?dimension=jurisdiction → cell per jurisdiction with pct`
- `Unit: trend returns ordered series across snapshot dates`

#### 9.2 — Regulatory change feed and horizon scanning

**What**: The filterable change feed and forward-looking alerts.

**Design**:
- `GET /api/v1/regulations/feed` → recent regulations + key events, filter by `jurisdiction, topic, urgency, type, date range`; sorted by publication/effective date.
- Horizon scanning: ingestion tags `regulation_type IN ('proposed_rule','consultation')` and creates `horizon_scan_alerts` with `expected_effective_date`, `confidence_level`. `GET /api/v1/horizon` lists upcoming items; `POST /api/v1/horizon/{id}/promote` links an alert to a final regulation when published (`horizon_scan.alert_promoted`).
- Subscriptions: users/orgs subscribe to jurisdiction/topic/industry → notified on matching new items.

**Testing**:
- `Integration: feed filtered by jurisdiction returns only matching regulations`
- `Integration: ingesting a proposed_rule creates a horizon_scan_alert`
- `Integration: promote alert → linked regulation_id set, audit alert_promoted`

#### 9.3 — Board-ready report export and OSCAL output

**What**: Exportable compliance reports and machine-readable control-mapping export.

**Design**:
- `GET /api/v1/reports/board?org&period` → JSON report: executive summary (optionally LLM-generated narrative — backlog feature), compliance %, top risks, overdue items, recent regulatory changes; renderable to PDF in frontend.
- `GET /api/v1/reports/audit-trail?from&to&entity_type` → chronological examination-ready export from `audit_log` (CSV + JSON), satisfying ISO 37301 audit-trail expectations.
- `export/oscal.py`: `GET /api/v1/export/oscal/{framework_id}` → NIST OSCAL JSON (assessment-results / component-definition) mapping obligations to controls (standards.md OSCAL alignment).

**Testing**:
- `Integration: board report returns compliance_pct and overdue_items counts`
- `Integration: audit-trail export CSV has one row per audit entry in range`
- `Unit: OSCAL export validates against OSCAL JSON schema (structural check)`

---

## Phase 10: Public API Surface, MCP Server, NL Q&A & Hardening

### Purpose
Finish the API-first promise and the AI-native edge: a stable, documented, OpenAPI-3.1 public API; an MCP server exposing regulations/obligations to AI agents (standards.md/Obsidian precedent); a natural-language regulatory Q&A endpoint (RAG over the obligation register); and production hardening (rate limits, OWASP API Top 10 review, observability). After this phase the platform is embeddable, agent-accessible, secure, and queryable in natural language.

### Tasks

#### 10.1 — Public API polish, versioning, and OpenAPI publication

**What**: Solidify the external contract.

**Design**:
- Stable `/api/v1` surface; consistent pagination (`limit/offset`, `X-Total-Count`), filtering, RFC 9457 errors.
- Per-endpoint OpenAPI tags/descriptions; `GET /openapi.json` (3.1) and Swagger UI; generate the frontend's typed `api-client.ts` from it.
- API keys for service-to-service (`POST /api/v1/auth/api-keys`, scoped, OAuth 2.0 client-credentials).

**Testing**:
- `Unit: openapi.json validates as OpenAPI 3.1`
- `Integration: paginated list returns X-Total-Count and respects limit/offset`
- `Integration: client-credentials token can read regulations, cannot write without scope`

#### 10.2 — MCP server and NL regulatory Q&A

**What**: Agent-accessible tools and a RAG Q&A endpoint.

**Design**:
- `mcp/server.py`: MCP tools `search_regulations(query)`, `get_obligation(id)`, `list_obligations_for_regulation(id)`, `semantic_obligation_search(query)`. Read-only, tenant-scoped via API key.
- `services/qa.py: answer(question, org)` — RAG: embed question → pgvector retrieve top-k obligations/regulations → prompt `QA_V1` ("Answer using only the provided regulatory context; cite obligation codes; say 'insufficient information' if not covered") → returns answer + cited obligation IDs. Example: "What does DORA Article 17 require and which controls address it?" joins retrieved obligations with their `obligation_control_mappings`.
- `POST /api/v1/qa` `{question}` → `{answer, citations:[obligation_id], confidence}`.

**Testing**:
- `Integration (mocked LLM, seeded obligations): qa about DORA → answer cites the DORA obligation code`
- `Unit: qa with no relevant context → "insufficient information", empty citations`
- `Integration: MCP search_regulations returns tenant-scoped results only`

#### 10.3 — Rate limiting, security review, observability

**What**: Production hardening.

**Design**:
- Redis token-bucket rate limiting per API key/user; per-source external rate limits already enforced.
- OWASP API Security Top 10 review checklist: BOLA (RLS + per-object org check), excessive data exposure (response schemas whitelist fields), security misconfiguration (CORS, headers), mass assignment (Pydantic input models exclude server-set fields).
- Structured JSON logging with correlation IDs; Prometheus `/metrics`; Sentry hook.
- Secrets via env/secret manager only; `auth_credentials_ref` resolves at runtime.

**Testing**:
- `Integration: exceeding rate limit → 429 with Retry-After`
- `Integration: PATCH obligation with organisation_id in body → ignored (mass-assignment guard)`
- `Integration: response for obligation excludes internal extraction_payload by default`
- `Security: cross-tenant object access attempt → 404 (BOLA test)`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Scaffolding        ─── required by everything
    │
Phase 2: Data Model & Migrations         ─── requires Phase 1
    │
Phase 3: Auth, RBAC & Audit Spine        ─── requires Phase 2
    │
Phase 4: Regulatory Content Ingestion    ─── requires Phase 3
    │
Phase 5: AI Obligation Extraction        ─── requires Phase 4
    │
    ├── Phase 6: Obligation Register, Mapping & Semantic Search ─── requires Phase 5
    │       │
    │       └── Phase 7: Impact Assessment Workflows & AI Scoring ─── requires Phase 6
    │               │
    │               └── Phase 8: Remediation Tasks & Integrations ─── requires Phase 7
    │
    └── Phase 9: Dashboards, Reporting & Horizon Scanning ─── requires Phase 6 (data) + 8 (task metrics)
            │
Phase 10: Public API, MCP, NL Q&A & Hardening ─── requires Phases 6–9
```

**Parallelism opportunities:**
- After Phase 5, **Phase 6** (obligation register/mapping/search) is the critical path; **Phase 9's** feed/horizon-scanning sub-tasks (9.2) depend only on ingestion (Phase 4) and can begin in parallel with Phase 6.
- Within Phase 4, the three concrete source adapters (4.2) can be built concurrently once the framework (4.1) exists.
- The **frontend** can be developed in parallel from Phase 3 onward against the OpenAPI spec, lagging each backend phase by one increment.
- Phase 8's external connectors (8.3) can be built in parallel with the escalation engine (8.2).

**MVP cut line (features.md "Must-have"):** Phases 1–4 + the register/mapping parts of Phase 6 (6.1, 6.2) + Phase 7 (workflow + questionnaire, AI scoring optional) + Phase 8 (8.1, 8.2) + Phase 9's audit-trail export (9.3). AI extraction (Phase 5), semantic search (6.3), integrations (8.3), horizon scanning (9.2), MCP/Q&A (10.2) are the "Should-/Nice-to-have" differentiators layered on top.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase implemented.
2. All unit and mocked-integration tests pass; real-integration tests pass against Dockerised Postgres/Redis (testcontainers).
3. `ruff check` and `ruff format --check` pass with no findings.
4. `mypy --strict` passes.
5. Docker image builds; `docker-compose up` brings the affected services to a healthy state.
6. The phase's feature works end-to-end (verified by at least one E2E test or a documented manual run).
7. New configuration options are documented in `.env.example` and `README.md`.
8. New or changed API endpoints appear in the auto-generated OpenAPI 3.1 document with descriptions and example payloads.
9. Alembic migration(s) created, run cleanly on an empty database, and are reversible (`downgrade` defined) where feasible.
10. Every mutating operation writes an immutable `audit_log` entry (verified by test).
11. Tenant isolation holds: no cross-organisation data access (verified by a BOLA/RLS test).
