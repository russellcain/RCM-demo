# Suggestion 1: Claim Lag and Cost-to-Collect Dashboard

- **RCM stage:** post-adjudication analytics. See `basis.md` §4 (The Payoff) and the RCM impact discussion in §3.
- **Depends on:** nothing. This is built first and lays the foundation that Suggestions 2 and 3 reuse.
- **Stack:** see `ADR/stack.md`.

## Goal

Import the payer claims export and show where money got stuck and what the delay cost the provider.

## What the sample data shows

- **Claim `26048177538`:** breast imaging follow-up, codes G0279, 77066 and 76641, date of service 02/12/2026.
  - Processed on 10/07 and paid on 10/14, **244 days after the service**.
  - Every other claim in the file was processed within 12–68 days.
  - It ended at 100% paid ($888.08 allowed, $0 to the patient). This matches the denied-then-overturned case in `basis.md` §3.
- **The dashboard should make that claim stand out immediately.**

## Cost model

- **Rework cost per flagged claim:** $25–$118 depending on how far the dispute escalated, compared with about $6.50 to submit a clean claim. Figures are from `basis.md` §4.
- **Working-capital cost:** `allowed_amount × days_over_median × (annual_rate / 365)`. The user can set `annual_rate`; the default is 8%.

---

## Milestone 0: Foundation

Shared scaffolding for every suggestion.

### S1-01: Repository scaffold and Compose setup

- **Scope:**
  - Set up the `api/`, `web/` and `infra/` folders and `docker-compose.yml` with `db`, `migrate`, `api` and `web`.
  - Add the `make up`, `make seed`, `make test` and `make lint` targets.
- **Acceptance criteria:**
  - From a fresh clone, `make up` serves the web app on `localhost:5173` and `GET /healthz` on `localhost:8000`.

### S1-02: Backend skeleton

- **Scope:**
  - FastAPI app with settings loaded from environment variables (pydantic-settings).
  - Structured logging.
  - SQLAlchemy 2.0 session dependency.
  - Initial Alembic migration.
- **Acceptance criteria:**
  - `alembic upgrade head` runs cleanly against the Compose database.
  - A pytest run with testcontainers passes.

### S1-03: Frontend skeleton

- **Scope:**
  - Vite + React + TypeScript app with routing, TanStack Query and a layout shell.
  - An `openapi-typescript` generation script that builds the client from `/openapi.json`.
- **Acceptance criteria:**
  - `pnpm gen:api` produces typed client code.
  - CI fails if the generated client differs from what is committed.

### S1-04: Authentication with local bypass

- **Scope:**
  - A `Principal` dependency for route handlers.
  - Auth0 JWT checks via JWKS.
  - `AUTH_MODE=local`, with seeded users `coder@demo`, `biller@demo` and `admin@demo`, plus a role switcher in the UI.
  - A startup check that refuses local mode in production.
- **Acceptance criteria:**
  - Routes protected by role return 403 for the wrong role in both auth modes.

### S1-05: Fixture scrubbing and synthetic data generator

- **Scope:**
  - A scrubber that replaces subscriber IDs, provider names and tax IDs in the source xlsx with consistent fake values.
  - A generator that produces N members and claims with realistic CPT mixes and lag distributions, including the mammography scenarios from `basis.md` §3.
- **Acceptance criteria:**
  - Running `make seed` with N set to 500 loads 500 claims in a repeatable way (seeded random generator).
  - No original identifiers remain anywhere in `fixtures/`.

## Milestone 1: Import

### S1-06: Claim data model

- **Scope:**
  - Tables:
    - `import_batch`.
    - `claim`: claim number, member, provider, tax ID, claim/processed/payment dates, network status.
    - `claim_line`: CPT, type of service, and the money columns billed, discount, allowed, not payable, deductible, plan percentage, paid, copay and patient responsibility.
  - Every money column is `NUMERIC(12,2)`.
- **Acceptance criteria:**
  - The migration applies cleanly.
  - Pydantic schemas round-trip `Decimal` values without precision loss.

### S1-07: xlsx parser

- **Scope:**
  - Find the header row automatically (it is row 5 in the sample; rows 1–4 are a logo and title).
  - Convert Excel serial dates such as `22594`, and also handle dates stored as text (`MM/DD/YYYY`).
  - Round floating-point amounts to two decimal places.
  - Group line rows into claims by claim number.
- **Acceptance criteria:**
  - The scrubbed sample produces 6 claims and 16 lines.
  - Claim `26048177538` has 3 lines totalling $888.08 allowed.

### S1-08: Import endpoint and UI

- **Scope:**
  - `POST /imports` accepts a multipart xlsx upload and returns a batch summary.
  - Re-importing the same claim updates the existing rows instead of creating duplicates.
  - A drag-and-drop upload page shows row counts and parse warnings.
- **Acceptance criteria:**
  - Importing the same file twice leaves the row counts unchanged.
  - A malformed file returns a 422 that names the row and column at fault.

## Milestone 2: Analytics

### S1-09: Lag metrics

- **Scope:**
  - A SQL view that computes, for each claim:
    - Service to claim days.
    - Claim to processed days.
    - Processed to paid days.
    - Total days.
  - `percentile_cont` medians and 90th percentiles by type of service and by provider.
- **Acceptance criteria:**
  - In the sample, claim `26048177538` shows 237 days to processing and 244 days to payment, and is the only claim above the 90th percentile.

### S1-10: A/R aging buckets

- **Scope:**
  - A materialized view that groups claims into 0–30, 31–60, 61–90 and 90+ day buckets by allowed amount.
  - Refreshed after each import.
- **Acceptance criteria:**
  - Bucket totals equal the total allowed amount for the batch.

### S1-11: Cost-of-delay calculator

- **Scope:**
  - A service that computes rework cost and working-capital cost for each flagged claim using the model above.
  - The rate and rework tier are configurable.
- **Acceptance criteria:**
  - Unit tests cover the boundaries of each rework tier.
  - Claim `26048177538` with default settings produces a known, fixed value.

### S1-12: Outlier flagging

- **Scope:**
  - Flag a claim when its lag is more than k × the median for its type of service (k defaults to 3), or when its processing date falls more than 90 days after the service.
  - Store each flag with a reason code (`LAG_OUTLIER`, `LATE_PROCESSING`).
- **Acceptance criteria:**
  - In the sample, exactly one claim is flagged.
  - Suggestion 3 reads these flags.

## Milestone 3: Dashboard UI

### S1-13: Summary tiles

- **Scope:** tiles for total allowed, total paid, total patient responsibility, median days to payment, flagged claim count and estimated cost of delay.
- **Acceptance criteria:** every tile value matches the API response, checked by a component test.

### S1-14: Aging and lag charts

- **Scope:**
  - Stacked bar chart of the aging buckets.
  - A dot chart of lag per claim, with outliers highlighted.
  - Clicking a claim opens its detail page.
- **Acceptance criteria:** the mammography claim appears clearly separated at the far right of the lag chart.

### S1-15: Claim detail timeline

- **Scope:**
  - A timeline from service to claim to processed to paid, with the gaps labelled in days.
  - A table of the claim's lines.
  - The cost-of-delay breakdown.
- **Acceptance criteria:** the claim detail page renders for every claim in the sample.

## Milestone 4: Hardening

### S1-16: Golden-claim test suite

- **Scope:** pytest tests that pin the parser output, lag metrics, aging buckets and cost figures for the scrubbed sample.
- **Acceptance criteria:** `make test` runs green; changing any rounding rule makes a test fail.

### S1-17: Playwright smoke test

- **Scope:** log in as `biller@demo`, upload the sample, see the flagged claim in the tiles and chart, and open its detail page.
- **Acceptance criteria:** the test runs headless in CI against `docker compose up`.

## Out of scope

- EDI 835 parsing. The xlsx export stands in for it.
- Comparing data across several payers.
- Exports to CSV or PDF.
