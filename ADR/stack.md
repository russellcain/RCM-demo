# ADR: Application Stack

- **Status:** Accepted
- **Date:** 2026-12-08
- **Scope:** A full-stack demo application that runs locally and is built around the RCM problem in `basis.md` and the sample payer export `ClaimResults (1).xlsx`.

## Context

The application needs to:

1. Import a payer claims export (xlsx) and turn it into structured claim data.
2. Run analytics over claim timing and cost (A/R aging, lag, cost to collect).
3. Re-adjudicate claim lines against versioned, layered rules (federal, state, payer, plan).
4. Run a work queue with background jobs and a feedback loop that learns from claim outcomes.
5. Start on a developer laptop with one command and work offline.

It is a demo. The goal is to show sound architecture and correct domain modeling, not production scale. Each choice below states what it costs at demo size and what the demo gives up.

## Decisions

### Backend: Python 3.12 + FastAPI

- **Libraries:**
  - Pydantic v2 for request/response and domain models.
  - SQLAlchemy 2.0 (typed ORM) with Alembic for migrations.
  - `uv` for dependency management.
  - `openpyxl` for parsing xlsx files.
- **Why:**
  - Python suits the data work here: parsing spreadsheets, rule evaluation, and LLM SDKs.
  - FastAPI generates an OpenAPI schema for free, and the frontend's types are generated from it.
  - Pydantic models act as the contract for claims, rules and adjudication results.
- **Tradeoffs:**
  - Slower than Go or Node for CPU-bound work. Irrelevant at demo volumes (hundreds to thousands of claim lines).
  - SQLAlchemy plus Alembic is heavier than raw SQL for a small schema. It pays off once the rule and feedback tables change shape during the roadmap.

### Database: PostgreSQL 16

- **Why Postgres rather than SQLite:** the domain uses Postgres features directly.
  - `NUMERIC(12,2)` for every money column, read into Python as `Decimal`. The source export contains values like `130.16999999999999`, which shows why floats are unacceptable for money.
  - Window functions and `percentile_cont` for lag statistics per type of service.
  - Materialized views for A/R aging buckets.
  - `jsonb` for rule logic, plus a `daterange` column for when each rule is in effect, with an exclusion constraint so two versions of the same rule can never be in effect at the same time.
  - A `job` table read with `FOR UPDATE SKIP LOCKED` serves as the background-work queue.
- **Tradeoffs:**
  - Needs a running container, where SQLite would need none. Docker Compose handles it.
  - Using the database as a queue caps throughput far below a dedicated broker. That is acceptable for a demo, and it removes Redis and Celery from the stack.

### Frontend: React + TypeScript (Vite)

- **Libraries:**
  - TanStack Query for server state.
  - TanStack Table for the claim and work-queue grids.
  - Recharts for the aging and lag charts.
- **API types:** the client is generated from FastAPI's OpenAPI schema with `openapi-typescript`, so the frontend types always match the API.
- **Tradeoffs:**
  - No SSR or Next.js. The app is an authenticated internal tool, so SEO and first-paint optimizations add complexity with no benefit.
  - Recharts is less flexible than d3 or visx, but more than enough for bar and line charts.

### Authentication: Auth0, with a local bypass

- **Production path:**
  - Auth0 SPA SDK on the frontend.
  - JWT checks (JWKS) in a FastAPI dependency.
  - Roles carried as claims in the token:
    - `coder` uses the coding and rules simulator.
    - `biller` uses the triage queue.
    - `admin` approves rule drafts.
- **Local default:** `AUTH_MODE=local` replaces Auth0 with a set of seeded users and a role switcher in the UI. The demo runs offline with no tenant setup.
- **Tradeoffs:**
  - Two auth paths must be kept in step. To limit the risk, both produce the same `Principal` object, and route handlers only ever see that object.
  - The local mode must never ship. A startup check refuses `AUTH_MODE=local` when `ENV=production`.

### Runtime: Docker Compose

- **Services:**
  - `db` (Postgres).
  - `migrate` (runs Alembic once, then exits).
  - `api`.
  - `web`.
- **Make targets:**
  - `make up` builds and starts everything.
  - `make seed` loads the fixtures.
  - `make test` runs the test suite.
- **Tradeoffs:** live reload inside containers is a little slower than running everything natively. Developers can still run `api` and `web` on the host against the Compose database.

### Infrastructure as code: Terraform for GCP, plan-only

- **What it defines (`infra/terraform/`):**
  - Cloud Run services for `api` and `web`.
  - Cloud SQL for Postgres.
  - Secret Manager.
  - An Artifact Registry repository.
- **How it is used:**
  - Written so that `terraform plan` succeeds.
  - Never applied as part of the demo.
- **Why:** it documents a realistic way to deploy without paying for cloud resources or needing cloud credentials to evaluate the project.
- **Tradeoffs:** a plan that is never applied can drift from reality without anyone noticing. CI runs `terraform validate` and `terraform plan` against a placeholder project to catch syntax and drift in the config itself.

### Kubernetes: not used

- **Why:**
  - Cloud Run gives autoscaling and zero-downtime deploys for stateless containers without a cluster to run.
  - Kubernetes manifests or Helm charts for three services would add operational surface the demo cannot justify.
- **When to revisit:**
  - Long-running workers that outgrow Cloud Run's limits.
  - Sidecars.
  - Several teams sharing one platform.

### AI integration: Claude API behind one service

- **Where it is used:**
  - Drafting candidate rules from pasted policy text, such as a plan's Summary Plan Description, a state statute or HRSA guidance.
  - Drafting appeal and reconsideration letters.
- **How it is built:**
  - One `ai/` module wraps the `anthropic` Python SDK.
  - It uses structured (schema-validated) output.
  - Every result is stored as a **draft** that a person must approve before it affects adjudication.
  - `AI_MODE=stub` returns fixed fixture responses, so tests and offline demos need no API key.
- **Tradeoffs:**
  - The demo stays honest because the LLM never adjudicates: it only proposes, and the deterministic rule engine decides.
  - The cost is that the human-approval UI must be built.

### Testing

- **pytest + testcontainers-postgres:** tests run against real Postgres, because the exclusion constraints, `jsonb` queries and window functions need it.
- **Golden-claim tests:** fixed tests built from the sample export (see the roadmap files for the specific claims).
- **One Playwright smoke test:** the main import-to-triage path.
- **Tradeoff:** containerized tests are slower to start than an in-memory database. The suite stays small enough that this does not matter.

## Corners deliberately cut

| Cut | Why it is acceptable for the demo | What production would need |
|---|---|---|
| No message broker | The Postgres `SKIP LOCKED` queue handles demo volume | Pub/Sub or Cloud Tasks |
| No Kubernetes | Cloud Run covers stateless services | Revisit only for complex workloads |
| Terraform is plan-only | Shows intent without cloud cost | Remote state, environments, CI apply |
| Local auth bypass | Lets the demo run offline | Auth0 only, with MFA and SSO |
| No PHI controls beyond fixtures | The data is synthetic or scrubbed | HIPAA logging, encryption, BAAs, audit trails |
| No EDI 837/835 support | The xlsx export stands in for an 835 remittance | X12 parsing, clearinghouse integration |
| No observability stack | Structured logs to stdout only | OpenTelemetry, metrics, alerting |

## Repository layout

```
implementation/
  api/              FastAPI app; domain/{claims,rules,triage}; ai/; alembic/
  web/              Vite React TS; generated API client
  rules/            versioned YAML: federal/, states/<st>/, payers/<payer>/
  fixtures/         source xlsx + synthetic claim generator
  infra/terraform/  GCP config, plan-only
  ADR/              decision records and roadmaps
  docker-compose.yml
  Makefile
  README.md
```

## Data handling note

The patient name in the source export is synthetic. The subscriber ID, provider names and tax IDs may be real. Before anything is committed, `fixtures/` must contain only scrubbed or generated data.
