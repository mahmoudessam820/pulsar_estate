# Pulsar Estate 🏗️ Architecture 


## 1. System overview

Pulsar Estate is a Python backend for collecting real-estate information from web sources, extracting and synthesizing insights with configurable LLM providers, attaching source evidence, calculating a deterministic confidence score, and persisting the result for user retrieval.

The repository implements a FastAPI application with:
- REST endpoints for authentication, insights, integrations, scheduled queries, billing, administration, health, and task events.
- A search → crawl → AI analysis → trust scoring → persistence pipeline.
- Pluggable search, crawler, LLM, and embedding provider abstractions.
- PostgreSQL persistence through SQLAlchemy's asynchronous ORM and Alembic migrations.
- Celery tasks for on-demand pipeline execution, using RabbitMQ as the broker.
- Redis for distributed pipeline locking, task-update Pub/Sub, and rate-limiting support.
- An APScheduler service started in the FastAPI application lifespan for scheduled queries.


## 2. Architecture at a glance

```mermaid
flowchart TB
    Client[API clients]
    API[FastAPI application]
    Auth[Authentication and authorization]
    Routes[API routes]
    Services[Application services]
    Pipeline[PipelineService]
    Search[DuckDuckGo search]
    Crawl[Crawl4AI crawler]
    LLM[Configurable AI provider]
    Trust[Deterministic trust scoring]
    Repo[Repository layer]
    DB[(PostgreSQL + pgvector)]
    Broker[RabbitMQ]
    Worker[Celery worker]
    Redis[(Redis)]
    Scheduler[APScheduler in API process]
    SSE[Server-Sent Events]

    Client --> API
    API --> Auth
    API --> Routes
    Routes --> Services
    Routes -->|on-demand task dispatch| Broker
    Broker --> Worker
    Worker --> Pipeline
    Services --> Pipeline
    Scheduler --> Pipeline
    Pipeline --> Search --> Crawl --> LLM --> Trust --> Repo --> DB
    Worker --> DB
    API --> DB
    API <--> Redis
    Worker <--> Redis
    API --> SSE
    Worker -->|publish task update| Redis
    Redis --> SSE
```

### Main execution paths

1. **Synchronous/admin and scheduled execution:** the caller constructs `PipelineService` through the factory and awaits `pipeline.run(...)`.
2. **On-demand user execution:** the API validates the request and entitlement, checks the semantic cache, creates a `pipeline_runs` record, and dispatches a Celery task on a cache miss.
3. **Task status:** the API reads `pipeline_runs`; this table is the application-level source of truth for task status. Celery's result backend is explicitly disabled.
4. **Task notifications:** the worker publishes user-scoped updates to Redis Pub/Sub. The API's SSE endpoint listens and streams those updates to the client.

## 3. Runtime components and responsibilities

| Component | Location | Responsibility |
|---|---|---|
| Application entry point | `app/main.py` | Creates FastAPI, registers routers, configures rate-limit handling, starts and stops APScheduler through lifespan |
| API routes | `app/api/routes/` | HTTP boundary, request validation, dependency injection, response mapping |
| API schemas | `app/api/schemas/` | Pydantic request/response contracts |
| Dependency wiring | `app/api/deps.py` | Builds repositories and application services around request-scoped database sessions |
| Authentication | `app/auth/` | JWT verification, API-key hashing/verification, current-user and admin dependencies |
| Pipeline orchestration | `app/core/pipeline/` | Provider assembly, orchestration, Celery task execution |
| Search providers | `app/providers/search/` | Search query normalization, DuckDuckGo search, URL filtering |
| Crawler provider | `app/providers/crawler/` | Crawl4AI browser-based extraction, content processing and metadata extraction |
| AI providers | `app/providers/ai/` | Common LLM interface and provider-specific implementations |
| Embedding providers | `app/providers/embedding/` | Generate query vectors for semantic-cache lookup |
| Trust subsystem | `app/trust/` | Source authority, freshness, evidence coverage, consensus, confidence label and explanation |
| Persistence | `app/data/models/`, `app/data/repositories/` | SQLAlchemy models and repository implementations |
| Scheduling | `app/scheduler/`, `app/core/scheduler/` | APScheduler adapter and scheduled-query application service |
| Events | `app/events/` | Redis Pub/Sub publishing and SSE event streaming |
| Monetization | `app/monetization/`, `app/billing/`, `app/payments/` | Plan limits, usage, entitlements, subscription and Stripe integration |
| Configuration | `app/config/settings.py` | Environment-backed settings and computed database/broker URLs |
| Database migrations | `alembic/` | Versioned PostgreSQL schema changes |

## 4. API layer

`app/main.py` creates the FastAPI application and registers these routers:

| Router | Prefix / area | Responsibility |
|---|---|---|
| Health | `/health` | Health check |
| Authentication | `/api/v1/auth` | User authentication and identity endpoints |
| Insights | `/api/v1/insights` | Retrieve insights, submit on-demand queries, inspect task status |
| Scheduled queries | `/api/v1/scheduled-queries` | Create, list, toggle and delete scheduled queries |
| Integrations | Integration routes | Create/list/revoke API keys and validate API-key access |
| Billing | Billing routes | Subscription and billing operations |
| Events | Events routes | User-scoped task event stream |
| Admin | `/admin` | Administrative pipeline execution, system insight access, role/plan administration |

The exact route contracts are defined in `app/api/routes/` and `app/api/schemas/`. Consult those files before changing public API behavior.

### Dependency injection

FastAPI dependencies in `app/api/deps.py` create repositories using the request's `AsyncSession` from `get_db()`. Application services such as `AuthService`, `ApiKeyService`, `UsageService`, `EntitlementService`, and `ScheduledQueryService` are assembled from those repositories.

This keeps route handlers from needing to construct SQLAlchemy queries directly for the main repository-backed operations.

## 5. Insight-generation pipeline

### 5.1 Provider assembly

`app/core/pipeline/factory.py` exposes `build_pipeline(db)`.

It constructs:
- `DuckDuckGoSearchProvider`
- `Crawl4AIProvider`
- The configured AI provider, selected from Ollama, Groq, OpenAI, Hugging Face, NVIDIA, or LM Studio
- `PostgresInsightRepository`

It injects these collaborators into `PipelineService`. Embedding provider selection is a separate factory function, `get_embedding_provider()`.

### 5.2 Pipeline sequence

```mermaid
sequenceDiagram
    participant Caller
    participant Pipeline as PipelineService
    participant Search as Search provider
    participant Crawl as Crawl4AI provider
    participant AI as AI provider
    participant Trust as Trust subsystem
    participant Repo as Insight repository
    participant DB as PostgreSQL

    Caller->>Pipeline: run(query, user_id)
    Pipeline->>Search: search(query)
    Search-->>Pipeline: filtered URL list
    alt URL count <= 7
        Pipeline-->>Caller: insufficient URLs error
    else enough URLs
        loop each URL
            Pipeline->>Crawl: crawl(url)
            Crawl-->>Pipeline: document + metadata
        end
        Pipeline->>AI: analyze(valid documents)
        AI-->>Pipeline: structured insights
        opt at least 5 valid documents
            Pipeline->>Trust: calculate_confidence(documents, AI result)
            Trust-->>Pipeline: score, label, components
        end
        Pipeline->>Repo: save(query, user, insights, sources)
        Repo->>DB: INSERT insight
        DB-->>Repo: saved Insight
        Repo-->>Pipeline: saved record
        Pipeline-->>Caller: result + insight_id
    end
```

`PipelineService.run()` currently:
1. Searches for URLs.
2. Returns an error when the search returns seven or fewer URLs.
3. Crawls each URL sequentially and discards documents with an error or empty content.
4. Returns an error if no valid documents remain.
5. Calls the AI provider to analyze the collected documents.
6. Calculates confidence only when at least five documents were collected.
7. Persists the result through `InsightRepositoryBase`.
8. Returns the result with the persisted `insight_id`.

The pipeline catches exceptions, logs them, and returns an error dictionary. Callers must check for the `"error"` key. `PipelineService.close()` closes the crawler when the provider exposes a `close` method.

### 5.3 Search

`DuckDuckGoSearchProvider` uses the `ddgs` package. It normalizes the query, requests up to 25 text results by default, extracts result URLs, applies meaningful-content filtering, and removes blacklisted URLs using helpers in `app/providers/search/utils.py`.

### 5.4 Crawling and document extraction

`Crawl4AIProvider` wraps Crawl4AI's asynchronous browser crawler. Its implementation configures browser/crawler strategies, content filtering and Markdown generation, and includes publication-date extraction logic. It is responsible for turning source pages into document records consumed by the AI stage.

The provider is stateful with lazy crawler initialization and exposes a cleanup method. Pipeline callers should reliably call `close()` after execution.

### 5.5 AI analysis

`AIProviderBase` defines the `analyze(documents)` contract. `BaseLLMProvider` supplies shared Map-Reduce behavior:
- Filters out documents without substantial content (the implementation requires content longer than 1,000 characters).
- Runs per-document extraction concurrently, with a semaphore limiting concurrency (default 3).
- Extracts structured claims/data points/sentiment for each source.
- Synthesizes the extracted material into a final summary, trends, market sentiment and evidence list.
- Parses provider output as JSON through a shared utility.

Concrete provider modules implement the provider-specific LLM call. The selected provider is controlled by configuration.

### 5.6 Trust and evidence

Trust scoring is implemented in `app/trust/`; it is not delegated to the LLM.

The current confidence calculation combines four normalized components:

| Component | Weight | Implementation |
|---|---:|---|
| Source strength | 40% | Average authority score for source domains |
| Evidence coverage | 20% | Fraction of evidence entries with a non-empty `source_url` |
| Freshness | 20% | Average freshness of available publication dates |
| Consensus | 20% | Number of source URLs, capped at five |

Formula:

`confidence = (source_strength × 0.40 + evidence_coverage × 0.20 + freshness × 0.20 + consensus × 0.20) × 100`

Current rules in `app/trust/rules.py` include:
- A configured domain-authority mapping, including UAE government and official domains, international/regional publishers and property sources.
- Default authority of `0.3` for unlisted domains.
- Freshness decays linearly over `MAX_DAYS = 365`; missing, invalid, future, or older-than-window dates score zero.
- Consensus is `min(number_of_source_urls / 5, 1.0)`.
- Evidence coverage checks that each evidence entry has a non-empty string `source_url`.

Confidence labels are `Very High` (85+), `High` (70+), `Moderate` (50+), `Low` (30+), and `Very Low` (below 30). `explain_confidence()` generates a human-readable explanation from the score components.

**Important interpretation:** the implementation measures configured domain reputation, publication-date freshness, evidence URL coverage, and source count. It does not independently verify that a cited page substantively proves a claim, nor does the consensus function deduplicate domains or establish statistical independence. The explanation's use of “independent sources” is therefore stronger than what the current `consensus_score()` function itself verifies.

## 6. Asynchronous on-demand execution and semantic cache

The on-demand endpoint in `app/api/routes/insights.py` follows this flow:

1. Authenticate the caller through the unified authenticated-user dependency (JWT or API key).
2. Check plan entitlement through `EntitlementService`.
3. Validate the query with safety and real-estate relevance checks.
4. Generate a query embedding through the configured embedding provider.
5. Search for a cached insight belonging to the user, using vector similarity (`max_distance=0.05`).
6. If embedding/cache lookup fails, attempt an exact-query cache fallback.
7. On a cache hit, create a successful `pipeline_runs` record with `is_cached=True`, a fixed `duration_seconds=0.15`, record usage, and return the cached insight reference immediately.
8. On a cache miss, create a pending `pipeline_runs` record and dispatch `execute_pipeline_task.delay(...)` to Celery.

The Celery worker:
- Acquires the global Redis pipeline lock.
- Creates its own async database session.
- Re-checks the user's daily quota at execution time.
- Builds and runs the pipeline.
- Updates `pipeline_runs` to success or failure.
- Increments usage on successful non-cached execution.
- Attempts to store the query embedding and a seven-day cache expiry on the saved insight.
- Publishes a task update to Redis.
- Closes the crawler and disposes the async SQLAlchemy engine when finished.

The `pipeline_runs` table, rather than Celery's result backend, is the status record used by the API. The status endpoint checks task ownership and permits an admin to inspect another user's run.

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI
    participant Ent as EntitlementService
    participant Embed as Embedding provider
    participant Cache as Insight repository
    participant DB as PostgreSQL
    participant MQ as RabbitMQ
    participant Worker as Celery worker
    participant Redis

    Client->>API: POST on-demand query
    API->>Ent: check_pipeline_access(user)
    API->>Embed: generate_embedding(query)
    API->>Cache: find_cached_insight(user, vector)
    alt Cache hit
        Cache-->>API: cached insight
        API->>DB: create successful cached pipeline_run + usage
        API-->>Client: success, insight_id, is_cached=true
    else Cache miss
        API->>DB: create pending pipeline_run
        API->>MQ: dispatch execute_pipeline_task
        API-->>Client: 202 Accepted, task_id
        MQ->>Worker: deliver task
        Worker->>Redis: acquire global lock
        Worker->>DB: re-check quota
        Worker->>Worker: search → crawl → analyze → score
        Worker->>DB: save insight + update pipeline_run
        Worker->>DB: increment usage + cache metadata
        Worker->>Redis: publish task update
    end
```

## 7. Scheduled queries

The repository contains two scheduling-related layers:
- `ScheduledQueryService` and its repository manage scheduled-query records.
- `APSchedulerService` in `app/scheduler/apscheduler_impl.py` polls for due queries every minute.

`app/main.py` starts one `APSchedulerService` instance in FastAPI's lifespan and shuts it down when the application exits.

For each due query, the scheduler:
1. Acquires the same global Redis lock used by other pipeline execution paths.
2. Builds a pipeline and runs it directly in the scheduler process.
3. Marks the scheduled query completed (`is_active=False`) after success.
4. On failure, moves `next_run_at` back by 24 hours to avoid a tight retry loop.
5. Releases the lock and closes pipeline resources.

The scheduled-query model stores `user_id`, `query_text`, `execution_time`, `timezone`, `is_active`, `last_run_at`, `next_run_at`, and timestamps.

**Current behavior to be aware of:** scheduled execution is run by APScheduler inside the FastAPI application process; it is not dispatched to Celery in the inspected implementation. A global Redis lock coordinates it with other pipeline paths.

## 8. Persistence and data model

PostgreSQL is accessed asynchronously through SQLAlchemy 2.x and `asyncpg`. The configured database image in Compose is `pgvector/pgvector:pg16`, which provides pgvector support for query embeddings.

### 8.1 Main tables

| Table / model | Purpose | Key relationships and fields |
|---|---|---|
| `users` / `User` | Account, role and plan identity | UUIDv7 PK; unique email; password hash; role, plan, active state and subscription metadata |
| `insights` / `Insight` | Persisted generated insight | UUIDv7 PK; nullable `user_id`; query, summary, confidence fields, JSONB raw AI output and sources, vector embedding, cache expiry |
| `pipeline_runs` / `PipelineRun` | Execution audit and task status | UUIDv7 PK; nullable user and insight FKs; status, error, duration, cache flag and timestamps |
| `scheduled_queries` / `ScheduledQuery` | User-defined scheduled queries | UUIDv7 PK; required user FK; query, execution time/timezone, active flag and next/last run |
| `usage_tracking` / `UsageTracking` | Daily usage counters | UUIDv7 PK; user FK; usage date, metric type and count; unique `(user_id, usage_date, metric_type)` |
| `api_keys` / `ApiKey` | Integration credentials | UUIDv7 PK; user FK; name, SHA-256 hashed key, prefix, active state and last-used timestamp |

### 8.2 Entity relationship diagram

```mermaid
erDiagram
    USERS ||--o{ API_KEYS : owns
    USERS ||--o{ SCHEDULED_QUERIES : creates
    USERS ||--o{ USAGE_TRACKING : consumes
    USERS o|--o{ INSIGHTS : generates
    USERS o|--o{ PIPELINE_RUNS : starts
    INSIGHTS o|--o{ PIPELINE_RUNS : result_for

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string role
        string plan
        boolean is_active
    }
    INSIGHTS {
        uuid id PK
        uuid user_id FK
        string query
        text summary
        float confidence_score
        jsonb raw_ai_output
        jsonb sources
        vector query_embedding
        datetime cache_expires_at
    }
    PIPELINE_RUNS {
        uuid id PK
        uuid user_id FK
        uuid insight_id FK
        string status
        text error
        float duration_seconds
        boolean is_cached
    }
    SCHEDULED_QUERIES {
        uuid id PK
        uuid user_id FK
        text query_text
        time execution_time
        string timezone
        boolean is_active
        datetime next_run_at
    }
    USAGE_TRACKING {
        uuid id PK
        uuid user_id FK
        date usage_date
        string metric_type
        int count
    }
    API_KEYS {
        uuid id PK
        uuid user_id FK
        string name
        string hashed_key UK
        string prefix
        boolean is_active
    }
```

`Insight.user_id` is nullable and uses `ON DELETE SET NULL`; `PipelineRun.user_id` and `PipelineRun.insight_id` are also nullable and use `ON DELETE SET NULL`. API keys, scheduled queries and usage records reference users with `ON DELETE CASCADE`.

### 8.3 Repositories and migrations

Repository interfaces and PostgreSQL implementations are in `app/data/repositories/`. Route/service code generally depends on repository abstractions rather than embedding persistence queries in route handlers.

Alembic configuration and revision scripts are in `alembic/`. The migration history in this snapshot includes creation of core tables, UUIDv7 users, API keys, scheduled queries, usage tracking, pipeline runs, user association for insights, and semantic-cache metadata. Apply migrations through the repository's configured Alembic workflow; do not assume `Base.metadata.create_all()` is the production schema-management path.

## 9. Authentication and authorization

Two credential mechanisms are implemented:

### JWT user authentication
- Login/authentication logic is in `app/auth/auth_service.py`.
- Token creation and verification are in `app/auth/jwt.py`.
- `get_current_user` verifies the Bearer token, loads the user, and rejects invalid or expired credentials.
- `get_current_admin_user` additionally checks the user's `role`.

### API-key integration authentication
- API keys are created and managed through `ApiKeyService`.
- The raw key is returned only when created; the stored value is a SHA-256 hash.
- The key prefix and name are stored as metadata.
- Authentication hashes the supplied key and looks up the stored hash.
- Revoked keys and inactive users are rejected.
- `get_authenticated_user` accepts either a JWT Bearer token or `X-API-Key`, allowing selected endpoints to serve both application users and integrations.

Admin endpoints use the admin-user dependency. Task-status retrieval verifies that the task belongs to the caller unless the caller is an admin.

## 10. Events and real-time task updates

The event path uses Redis Pub/Sub and Server-Sent Events (SSE):

1. A worker calls `publish_task_update(...)`.
2. The publisher validates a `TaskCompletionEvent`, serializes it to JSON, and publishes to `task_updates:{user_id}`.
3. The API event manager subscribes to that user-specific channel.
4. `event_generator()` forwards messages as SSE `data:` frames and sends periodic comment pings to keep the connection alive.
5. The connection is unsubscribed and its listener task is cancelled when the client disconnects.

This provides push-style task updates alongside the polling endpoint backed by `pipeline_runs`.

## 11. Monetization and payments

The code separates plan/usage policy from route handlers:
- `app/monetization/plans.py` and `limits.py` define plans and limits.
- `UsageService` works with the usage repository.
- `EntitlementService` checks access to on-demand pipeline runs and scheduled queries and records usage.
- `app/billing/` contains subscription-related logic.
- `app/payments/` defines a payment gateway abstraction, Stripe implementation and webhook module.
- Billing and admin routes expose account/subscription and plan-management operations.

The presence of these modules does not by itself establish that a live Stripe account, webhook endpoint, or production billing configuration is deployed.

## 12. Infrastructure and configuration

### 12.1 Docker Compose services

The supplied `docker-compose.yml` defines:
- `db`: `pgvector/pgvector:pg16`, persistent PostgreSQL volume and readiness check.
- `rabbitmq`: RabbitMQ management image and readiness check.
- `redis`: Redis 7 with persistent volume and readiness check.
- `app`: builds from `docker/Dockerfile`, exposes port 8000, reads `.env`, and waits for healthy database and RabbitMQ services.

`docker-compose.override.yml` is a local-development override that mounts the source tree and enables Uvicorn reload.

The Dockerfile uses a Python 3.12 slim multi-stage build, installs dependencies, copies the application and Alembic files, runs as a non-root `pulsar` user, and starts Uvicorn through `docker/entrypoint.sh`.

### 12.2 Configuration

`app/config/settings.py` uses Pydantic Settings with the `DPP_` environment prefix and `.env` file support. It computes:
- An async SQLAlchemy PostgreSQL URL.
- A RabbitMQ/AMQP Celery broker URL.
- A PostgreSQL result-backend URL (although the Celery app config sets its result backend to `"disabled"`).

Configuration includes AI provider/model selection, embedding provider/dimension, credentials, database, RabbitMQ, Redis, scheduler timezone, and rate limits. Production settings enforce non-empty JWT/admin secrets and non-default database/RabbitMQ passwords.

Never commit `.env` or real credentials. Use `.env.example` as a template and supply environment-specific secrets securely.

### 12.3 CI

`.github/workflows/ci.yml` defines the repository's GitHub Actions CI workflow. Review that file for the exact current checks; do not infer deployment or release automation from the existence of CI alone.

## 13. Reliability, concurrency and operational behavior

- A shared Redis lock key (`GLOBAL_PIPELINE_LOCK_KEY`) is used by admin-triggered, Celery and scheduled pipeline execution paths to avoid overlapping intensive pipeline runs.
- Celery tasks are configured for automatic retry on exceptions, with backoff and up to ten retries.
- Celery task time limit is configured to 1,800 seconds.
- Pipeline run state is persisted in PostgreSQL.
- Crawler resources are closed in pipeline callers' cleanup paths.
- The worker disposes the async SQLAlchemy engine after a task to avoid event-loop/connection reuse problems across `asyncio.run()` calls.
- Rate limiting is configured through SlowAPI and Redis-backed settings.

These are implementation mechanisms, not guarantees of high availability. The current Compose topology and process lifecycle have important deployment caveats (see next section).

---

## 14. Key files for developers

When tracing a feature, start with these files:

| Concern | Start here |
|---|---|
| Application startup and router registration | `app/main.py` |
| Runtime settings | `app/config/settings.py` |
| Database lifecycle | `app/core/database.py` |
| Route dependencies | `app/api/deps.py` |
| Pipeline construction | `app/core/pipeline/factory.py` |
| Pipeline behavior | `app/core/pipeline/pipeline_service.py` |
| Background task lifecycle | `app/core/pipeline/tasks.py` |
| On-demand API and cache flow | `app/api/routes/insights.py` |
| AI Map-Reduce behavior | `app/providers/ai/base.py` |
| Search and crawl | `app/providers/search/`, `app/providers/crawler/` |
| Trust score | `app/trust/rules.py`, `app/trust/scoring.py`, `app/trust/explainer.py` |
| ORM schema | `app/data/models/` |
| Persistence contracts | `app/data/repositories/base.py` |
| Scheduled execution | `app/scheduler/apscheduler_impl.py` |
| Redis events and SSE | `app/events/` |
| Authentication | `app/auth/` |
| Schema history | `alembic/versions/` |
| Container topology | `docker-compose.yml`, `docker-compose.override.yml` |

---