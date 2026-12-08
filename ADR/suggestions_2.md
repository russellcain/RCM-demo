# Suggestion 2: Preventive Mandate Simulator

- **RCM stage:** pre-submission coding guidance and payer adjudication logic. See `basis.md` §1 (federal mandate), §2 (state rules), §3 (coding use cases) and §5 (AI injection points 3 and 4).
- **Depends on:** Suggestion 1, Milestones 0 and 1 (scaffold, auth, claim model, import).
- **Stack:** see `ADR/stack.md`.

## Goal

Re-adjudicate each imported claim line under different rule sets and show where they disagree:

- **Legacy HDHP logic:** advanced imaging and diagnostic codes go to the deductible.
- **2026 HRSA preventive mandate:** follow-up imaging needed to complete a screening has $0 cost sharing.
- **State rules layered on top:** for example, Florida SB 158 for state employee plans.

The simulator also tells coders which diagnosis codes, in which order, and which modifiers a given patient scenario needs.

## The data gap

The payer export has **no ICD-10 codes**. Without them, the engine cannot check the Z12.3x / R92.3x pairing.

The simulator fills the gap with a diagnosis-enrichment step, and that step doubles as the coding guidance from `basis.md` §3.

## Demo scenario

- **Claim `26048177538`** (G0279, 77066, 76641) goes straight to diagnostic codes, with no screening mammogram (77067) in the history.
- **Under legacy HDHP rules:** about $888.08 goes to the patient's deductible.
- **Under 2026 rules, with "inconclusive screening, R92.2" as the history:** the patient owes $0.
- **The simulator shows:**
  - That difference.
  - Which rule caused it.
  - What history or coding would have qualified the claim cleanly.

---

## Milestone 1: Rule model

### S2-01: Rule schema and storage

- **Scope:**
  - A `rule` table with these columns:
    - `jurisdiction`: one of `federal`, `state`, `payer` or `plan`.
    - `jurisdiction_key`, for example `FL` or a payer ID.
    - `plan_types`, an array, for example `HDHP` or `PPO`.
    - `effective`, a `daterange`.
    - `priority`.
    - `logic`, a `jsonb` column.
    - `source_citation`.
    - `status`: one of `draft`, `approved` or `retired`.
  - An exclusion constraint so that two approved versions of the same rule key can never have overlapping effective dates.
- **Acceptance criteria:**
  - Inserting an approved rule whose dates overlap an existing version fails at the database.

### S2-02: Rule language

- **Scope:**
  - A small declarative format (YAML, validated by Pydantic).
  - **Match on:**
    - CPT codes or ranges.
    - ICD-10 codes, either as the primary diagnosis or anywhere on the claim.
    - Modifiers.
    - Patient age and sex.
    - A history requirement: a CPT or ICD code within N days before the service.
  - **Outcomes:**
    - The cost-share bucket: `preventive_0`, `deductible` or `coinsurance`.
    - A required modifier.
    - A coding guidance message.
- **Acceptance criteria:**
  - A JSON Schema is published for the format.
  - Invalid YAML is rejected with errors that name the exact field.

### S2-03: Seed rule library

- **Scope:** write the following rules in `rules/` with citations:
  - **Federal:**
    - 42 U.S.C. § 300gg-13 screening rule (77067 + 77063 with Z12.31).
    - 2026 HRSA follow-up imaging rule (77065, 77066, G0279, 76641, 77049 with screening or R92.2 history).
    - GG modifier for same-day conversion from screening to diagnostic.
  - **State:** Florida SB 158, covering supplemental screening for state group plans without an abnormal result.
  - **Payer legacy baseline:** a rule that sends advanced imaging on an HDHP to the deductible, used for comparison.
- **Acceptance criteria:** `make seed` loads every rule; each rule has a `source_citation`.

## Milestone 2: Engine

### S2-04: Rule resolution

- **Scope:**
  - Given a claim line, the member's state, plan type and date of service, collect the rules in effect.
  - Order them by jurisdiction precedence (plan, then payer, then state, then federal; the more favourable outcome wins ties), then by priority.
- **Acceptance criteria:**
  - Unit tests cover:
    - Precedence between jurisdictions.
    - Ties.
    - Rules that have expired.

### S2-05: History lookup

- **Scope:**
  - Query the member's claims in the N days before the service (90 by default) for a matching CPT or ICD code.
  - Indexed on (member, service date).
- **Acceptance criteria:**
  - A synthetic member with a 77067 sixty days earlier satisfies the HRSA follow-up rule.
  - The same 77067 one hundred days earlier does not.

### S2-06: Adjudication simulation

- **Scope:**
  - `POST /simulate` takes one claim and one or more rule-set profiles, for example `legacy_hdhp` and `hrsa_2026` or `hrsa_2026 + FL`.
  - For each line and each profile it returns:
    - The cost-share bucket.
    - The expected patient responsibility.
    - The rule IDs that fired.
    - A plain-English explanation of the decision.
- **Acceptance criteria:**
  - Golden test: claim `26048177538` produces about $888.08 under legacy HDHP rules and $0 under `hrsa_2026` with R92.2 history.

### S2-07: Variance report

- **Scope:**
  - Compare the simulated patient responsibility with what the payer actually charged, for every imported claim.
  - Store any difference as a flag with reason code `MANDATE_VARIANCE`.
- **Acceptance criteria:**
  - Flags are stored in the same table as Suggestion 1's outlier flags.
  - Suggestion 3 reads them without any changes.

## Milestone 3: Coding guidance UI

### S2-08: Diagnosis enrichment wizard

- **Scope:**
  - For a claim with no ICD-10 codes, ask which use case applies:
    - Asymptomatic, routine screening.
    - Dense breasts with no prior screening.
    - Inconclusive screening (R92.2).
    - Same-day conversion from screening to diagnostic.
    - Symptomatic (lump or pain).
  - Save the answer as a `dx_assumption` on the claim. It never overwrites source data.
- **Acceptance criteria:**
  - Every option maps to a test fixture.
  - The saved assumption appears on the simulation output.

### S2-09: Use case cards

- **Scope:**
  - For the chosen scenario, show the correct primary and secondary ICD-10 codes, the order of diagnosis pointers (Box 21A first), the CPT codes and any modifier (GG).
  - Content comes from the rule library's coding guidance messages, so it is never hard-coded in the UI.
- **Acceptance criteria:**
  - Editing a rule's guidance text changes the card text with no frontend deploy.

### S2-10: Side-by-side comparison view

- **Scope:**
  - Lines shown as rows and rule-set profiles as columns, with the bucket, patient amount, the rule that fired and the difference highlighted.
  - Picking a state reveals how that state's rules change the result.
- **Acceptance criteria:**
  - A `coder@demo` user can go from import to a comparison of claim `26048177538` in three clicks or fewer.

## Milestone 4: AI-assisted rule drafting

### S2-11: Policy-to-rule drafting service

- **Scope:**
  - `POST /rules/draft` accepts pasted policy text (a Summary Plan Description excerpt, statute or guidance).
  - The Claude API returns rule YAML that must validate against the S2-02 schema, plus a citation quote for each condition.
  - The result is saved with `status=draft`.
  - `AI_MODE=stub` returns fixed fixtures instead.
- **Acceptance criteria:**
  - Output that does not validate is retried once, then surfaced as an error. It is never saved as a rule.

### S2-12: Rule review and approval

- **Scope:**
  - An admin-only screen showing:
    - The draft YAML.
    - The source text with the quoted citations highlighted.
    - A dry-run of how the draft would change simulation results across the imported claims.
  - Actions: approve, edit or reject.
- **Acceptance criteria:**
  - Only `admin` users can approve.
  - Approval goes through the S2-01 overlap constraint.

## Milestone 5: Hardening

### S2-13: Rule regression suite

- **Scope:**
  - Every rule in `rules/` has at least one test that should match and one that should not.
  - CI fails if a rule is added without tests.
- **Acceptance criteria:** coverage report per rule ID.

### S2-14: Scaling to more states

- **Scope:**
  - A documented process and folder template for adding a state (`rules/states/<st>/`).
  - Test fixtures for each state.
  - A coverage matrix page listing which states have rules.
- **Acceptance criteria:** adding a second state requires only YAML and tests, with no Python changes.

## Out of scope

- Real-time eligibility lookups or payer APIs (FHIR CRD/DTR/PAS).
- Medicare-specific logic (42 CFR § 410.34) beyond a stub rule.
- Pricing or fee schedules. The allowed amount is taken from the claim as given.
