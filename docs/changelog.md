# Changelog: decisions that supersede the baseline documents

The four baseline PDFs (PRD v1.5, Architecture v0.4, Database Design v0.4,
API Contracts v0.3) are not edited. Where this file conflicts with them,
this file wins.

## Phase 6: repository structure

### 1. `review` module renamed to `comparison`
- Was: Architecture §5 lists a `review` module.
- Now: the module is called `comparison`. `review_status` and assessment
  edits moved to `candidates`.
- Why: after the move, the module only holds the comparison table and the
  comparison summary. The old name no longer described its job.

### 2. Table ownership moved to `candidates`
- Was: Architecture §5 describes modules per feature without assigning tables.
- Now: `candidates` owns candidates, evaluations, evidence_quotes and
  summaries. `screening` owns screening_runs and run_items and writes
  evaluations through a function in the `candidates` service.
- Why: editing an assessment changes evaluations, candidate counts and the
  summary's stale flag in ONE transaction (API Contracts §6.1). Tables that
  change together must belong to one module, otherwise the transaction
  crosses module boundaries.

### 3. `guardrails` moved from the shared module to `domain/`
- Was: Architecture §5 puts `guardrails` in the shared modules.
- Now: `backend/app/domain/guardrail.py`.
- Why: it is pure rule-based logic (text in, flags out) with no I/O, so it
  belongs with the other pure logic and can be unit tested without
  infrastructure. The import-linter contract keeps it pure.

### 4. `run_status.py` added to `domain/`
- Was: the run state machine is listed as a deterministic component only.
- Now: `domain/run_status.py` computes a run's status from its items
  (Database Design §5.2).
- Why: the rules are pure logic, so they are testable without Celery or DB.

## Clarifications between baseline documents

### 5. Candidate status `ready`
- Was: PRD FR-3 calls the state "text extracted".
- Now: Database Design §5.1 states are used: uploaded, processing, ready,
  unreadable, failed.
- Why: ingestion continues after extraction (redaction, token count), so
  `ready` means fully prepared for screening.

# Open items:
- TODO(gateway milestone): add contract "provider libraries only in llm_gateway"
- (forbid groq/openai outside app.llm_gateway) once llm_gateway exists
- and the provider library is installed.