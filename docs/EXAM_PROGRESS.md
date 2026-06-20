# Exam Progress Dashboard

Last updated: 2026-06-20.

Purpose: quick progress view for executing `docs/EXAM_EXECUTION_BACKLOG.md`.

## Counters

| Area | Done | Total | Remaining | Current State |
|---|---:|---:|---:|---|
| Work packages | 12 | 12 | 0 | `EXAM-00..EXAM-11` done |
| Exam tasks | 5 | 5 | 0 | Tasks 1-5 drafted and checklist-covered |
| Milestones | 5 | 5 | 0 | `M0..M4` done |

## Current Step

| Field | Value |
|---|---|
| Current package | None |
| Next package | None |
| Next exam task | None |
| Required inputs | None |
| Expected output | Completed |

## Work Package Status

| Package | Status | Exam Task | Notes |
|---|---|---|---|
| `EXAM-00` | DONE | Frame | Core thesis written |
| `EXAM-01` | DONE | Task 1 | Layered DWH objects written |
| `EXAM-02` | DONE | Task 1 | Hotel SCD2 and `partner_flg` history written |
| `EXAM-03` | DONE | Task 1 | Booking event fact and deduplication written |
| `EXAM-04` | DONE | Task 1 | ETL methods, DQ, idempotency written |
| `EXAM-05` | DONE | Task 2 | S3 delivery and data contract written |
| `EXAM-06` | DONE | Task 3 | Tooling matrix written |
| `EXAM-07` | DONE | Task 4 | Second source architecture written |
| `EXAM-08` | DONE | Task 5 | Trust and operations written |
| `EXAM-09` | DONE | Final assembly | Cross-section consistency pass completed |
| `EXAM-10` | DONE | Review | Scoring checklist closed |
| `EXAM-11` | DONE | Release | Final editing and readiness checks passed |

## Exam Task Status

| Exam Task | Points | Status | Blocking Packages |
|---|---:|---|---|
| Task 1: TripMate DWH | 3 | OK | None |
| Task 2: S3 delivery | 2 | OK | None |
| Task 3: tools | 2 | OK | None |
| Task 4: new source | 2 | OK | None |
| Task 5: trust | 1 | OK | None |

## Update Rule

After each execution step:

1. Update package status in `docs/EXAM_EXECUTION_BACKLOG.md`.
2. Update requirement coverage in `docs/EXAM_SCORING_CHECKLIST.md`.
3. Update this dashboard counters and next package.
4. If a key assumption changes, update `docs/EXAM_DECISION_LOG.md`.

## Validation Evidence

Latest validation: 2026-06-20.

| Check | Result |
|---|---|
| Final answer has no `TODO` placeholders | OK |
| Active checklist `FIX` items | None |
| Work packages done | `12/12` |
| Exam task summaries OK | `5/5` plus whole-answer OK |
| Milestones done | `5/5` |
| Secret leak scan over README/AGENTS/docs | OK |
| `python3 -m json.tool monakhov_exam.ipynb` | OK |
| `docker compose -f docker-compose.local.yml config --quiet` | OK |
| `uv sync --locked --extra dbt --dev` | OK |
| Challenge gaps from strict review | Resolved: booking fields, booking-to-partner-count join, booking/event count separation, SCD2 validity date and granularity, city disappearance handling, S3 overwrite clarification, ClickHouse removed |
| PlantUML diagrams | Added and embedded: layered DWH, DDS model, multi-source extension, DQ/trust loop |
| Simplified final answer | Added `docs/EXAM_FINAL_ANSWER_SIMPLIFIED.md` as a compact handoff version |
| DOCX final reports | Added and validated `docs/reports/EXAM_FINAL_ANSWER_FULL.docx` and `docs/reports/EXAM_FINAL_ANSWER_SIMPLIFIED.docx` |
