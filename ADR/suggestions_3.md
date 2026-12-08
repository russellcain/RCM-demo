# Suggestion 3: Denial Triage and Closed-Loop Learning Queue

- **RCM stage:** exception handling, appeals and pre-submission scrubbing. See `basis.md` §3 ("How to Prevent Future Denials") and §5 (exception triage, closed-loop feedback, AI injection points 2 and 4).
- **Depends on:**
  - Suggestion 1, Milestones 0 and 1, plus the outlier flags from S1-12.
  - Suggestion 2's variance flags (S2-07) are used if they exist, but are not required.
- **Stack:** see `ADR/stack.md`.

## Goal

Give the billing team a work queue that:

- Catches claim anomalies before the patient receives a statement.
- Drafts the paperwork needed to resolve each one.
- Learns from outcomes, so that the next claim with the same risky pattern is flagged before it is submitted.

## What the sample data shows

### Possible duplicate on 05/01/2026

- **What happened:** the same provider billed the same date of service three times:
  - Claim `26125193319`: 99214.
  - Claim `26169157522`: 99213.
  - Claim `26182326343`: 99213.
- **How the payer processed them:**
  - One line was marked not payable ($237).
  - The other two were **both** applied to the deductible ($154.65 + $106.83).
- **Likely cause:** a corrected claim was processed as a new claim instead of replacing the original.
- **Impact:** the patient may have been overcharged $106.83.

### Overturned denial

- **Claim:** `26048177538`.
- **What happened:** the claim took 244 days to pay and was paid in full in the end.
- **What the queue does with it:** once it is marked overturned, it becomes training signal for the scrubber.

---

## Milestone 1: Detectors

### S3-01: Detector framework

- **Scope:**
  - A `Detector` interface: given a claim and its context, it returns zero or more `Finding` objects, each with a reason code, severity, estimated dollar impact and evidence.
  - Detectors are registered in code and run as background jobs after each import.
- **Acceptance criteria:**
  - A new detector can be added in one file plus one test, with no change to the framework.

### S3-02: Background job queue

- **Scope:**
  - A Postgres `job` table read with `FOR UPDATE SKIP LOCKED`.
  - A worker process in Compose.
  - Retries with backoff, and a dead-letter status for jobs that keep failing.
- **Acceptance criteria:**
  - Killing the worker part-way through a job leaves no job lost or run twice; tested with two workers running at once.

### S3-03: Duplicate and corrected-claim detector

- **When it fires:** claims share a member, provider and date of service, and any of these hold:
  - There is more than one E/M code (99202–99215) without modifier 25.
  - The same CPT appears more than once.
  - Some lines on the same date were paid or sent to the deductible while others were denied.
- **Reason code:** `POSSIBLE_DUPLICATE`.
- **Estimated impact:** the smallest amount of patient responsibility that may have been charged twice.
- **Acceptance criteria:**
  - In the sample, the 05/01 cluster produces exactly one finding with an estimated impact of $106.83.

### S3-04: Flag adapters for other suggestions

- **Scope:** turn the flags from S1-12 (`LAG_OUTLIER`, `LATE_PROCESSING`) and S2-07 (`MANDATE_VARIANCE`) into Findings. If Suggestion 2 is not installed, skip its flags without error.
- **Acceptance criteria:**
  - Claim `26048177538` gets a lag finding and, when Suggestion 2 is present, a mandate-variance finding.
  - Both findings are attached to the same work item.

## Milestone 2: Work queue

### S3-05: Work item model

- **Scope:**
  - A `work_item` table with:
    - The claim.
    - The findings, as an array.
    - Status: `open`, `in_progress`, `submitted`, `overturned`, `upheld` or `closed_no_action`.
    - The assigned user.
    - A due date.
    - A `patient_statement_hold` flag.
  - Findings for the same claim are merged into one work item.
- **Acceptance criteria:**
  - Re-running the detectors does not create duplicate work items.
  - The status history is recorded in an append-only table.

### S3-06: Queue UI

- **Scope:**
  - A TanStack Table grid that can be sorted by estimated dollar impact, age and severity.
  - Filters for reason code, status and assignee.
  - Bulk assignment.
  - Visible only to `biller` and `admin` roles.
- **Acceptance criteria:**
  - With the sample loaded, the queue shows two items:
    - The 05/01 duplicate.
    - The mammography lag.

### S3-07: Work item detail and suggested actions

- **Scope:**
  - The claim lines, the evidence behind each finding, and suggested actions taken from a playbook keyed by reason code:
    - Resubmit with frequency code 7 (replacement claim).
    - Attach density notes.
    - Request a predetermination.
    - Confirm the diagnosis pointer order.
    - Put the patient statement on hold.
  - Choosing "place hold" sets `patient_statement_hold`.
- **Acceptance criteria:**
  - Every reason code has at least one playbook action.
  - The hold is visible on the claim detail page from Suggestion 1.

## Milestone 3: Correspondence

### S3-08: Appeal and reconsideration letter drafting

- **Scope:**
  - `POST /work-items/{id}/letter` builds a letter from:
    - The claim facts.
    - The text of the rule or citation involved (from Suggestion 2's library when available).
    - The claim number (ICN) being referenced.
  - The Claude API writes the letter, with fixed templates under `AI_MODE=stub`.
  - Letters are saved as drafts that the user can edit.
- **Acceptance criteria:**
  - Every letter for the mammography claim cites 42 U.S.C. § 300gg-13 and the HRSA 2026 guidance.
  - No letter is ever sent automatically.

### S3-09: Recording outcomes

- **Scope:**
  - The user records the result: `overturned` (with the amount recovered and the new ICN) or `upheld`.
  - Each outcome writes one row to `outcome_feedback`, keyed by CPT set, ICD set, plan type, payer and reason code.
- **Acceptance criteria:**
  - Marking `26048177538` as overturned writes one row for each line's CPT/plan combination.

## Milestone 4: Closed loop

### S3-10: Pre-submission risk scorer

- **Scope:**
  - `POST /scrub` takes a claim that has not been submitted yet.
  - It scores the risk of denial from the overturn rate in `outcome_feedback` for matching combinations, with simple Bayesian smoothing so a single overturn does not produce 100% certainty.
  - It returns the score and the matched history.
- **Acceptance criteria:**
  - Before any feedback exists, a new 77066 + 76641 HDHP claim scores at the prior.
  - After `26048177538` is marked overturned, the same claim scores higher and cites that claim as evidence.

### S3-11: Scrubber UI

- **Scope:**
  - A form, or a JSON paste, to enter a claim that has not been submitted.
  - Shows the risk score, matched history and suggested fixes before submission, reusing the S3-07 playbook and the S2-09 coding cards when they exist.
- **Acceptance criteria:**
  - The end-to-end demo works: mark overturned, then scrub a new identical claim, then see it flagged with a fix.

### S3-12: Feedback metrics

- **Scope:** a small panel showing overturn rate by reason code, total dollars recovered, average days to resolve, and estimated rework cost avoided (using the cost model from Suggestion 1).
- **Acceptance criteria:** the panel's numbers match the `outcome_feedback` totals.

## Milestone 5: Hardening

### S3-13: Golden-claim tests

- **Scope:** pin the sample's detector output (the 05/01 duplicate at $106.83, the mammography lag), work item merging, and the risk score before and after feedback.
- **Acceptance criteria:** `make test` runs green.

### S3-14: Playwright closed-loop smoke test

- **Scope:**
  1. Log in as `biller@demo`.
  2. Import the sample.
  3. Open the mammography work item.
  4. Draft a letter (stub mode).
  5. Mark the claim overturned.
  6. Scrub an identical new claim.
  7. Check the claim is flagged with elevated risk.
- **Acceptance criteria:** the test runs headless in CI.

## Out of scope

- Submitting claims to a clearinghouse (EDI 837) or receiving remittances (835).
- Machine-learning models beyond smoothed frequency scoring. The `outcome_feedback` table is designed so a trained model could replace the scorer later.
- Generating patient statements. The queue only sets a hold flag.
