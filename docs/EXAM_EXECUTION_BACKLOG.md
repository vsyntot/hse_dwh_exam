# Exam Execution Backlog

Purpose: executable backlog for preparing the final answer to `Экзамен по курсу Базы данных и хранилища данных 2026.docx`.

Primary plan: `docs/EXAM_WORK_PLAN.md`.

Detailed analysis: `docs/EXAM_TASKS_DETAILED_ANALYSIS.md`.

Final answer target: `docs/EXAM_FINAL_ANSWER_DRAFT.md`.

## 1. How To Use This Backlog

Status values:

| Status | Meaning |
|---|---|
| `TODO` | Not started |
| `IN_PROGRESS` | Currently being written or reviewed |
| `REVIEW` | Draft exists, needs review |
| `DONE` | Meets acceptance criteria |
| `BLOCKED` | Needs user decision or missing input |

Rules:

- Update status when a work package moves forward.
- Do not mark `DONE` without evidence in `docs/EXAM_FINAL_ANSWER_DRAFT.md` or a supporting document.
- If a work package changes a key assumption, update `docs/EXAM_DECISION_LOG.md`.
- If a section is finalized, update `docs/EXAM_SCORING_CHECKLIST.md` with evidence links/line references where possible.

## 2. Milestones

| Milestone | Goal | Exit Criteria | Status |
|---|---|---|---|
| M0 | Execution setup | Backlog, briefs, checklist, decision log, draft template exist | DONE |
| M1 | Architecture core | Task 1 draft covers layers, tables, SCD2, booking dedup, ETL methods | DONE |
| M2 | Source and tooling | Task 2 and Task 3 drafts complete and consistent with Task 1 | DONE |
| M3 | Multi-source and trust | Task 4 and Task 5 drafts complete | DONE |
| M4 | Final review | Checklist closed, review protocol completed, final text coherent | DONE |

## 3. Dependency Graph

```text
EXAM-00
  -> EXAM-01 -> EXAM-02 -> EXAM-03 -> EXAM-04
       -> EXAM-05
       -> EXAM-06
       -> EXAM-07
  -> EXAM-08
  -> EXAM-09 -> EXAM-10 -> EXAM-11
```

Notes:

- EXAM-01 is the anchor package. Most other packages should reference its architecture.
- EXAM-05 and EXAM-06 should not be written as generic answers; they must derive from EXAM-01..04.
- EXAM-07 should reuse the source lineage/key choices made in EXAM-01.
- EXAM-08 should reuse DQ, lineage, and SLA ideas from all previous sections.

## 4. Backlog Items

### EXAM-00: Core Thesis And Answer Frame

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Product/Exam Lead |
| Inputs | Exam doc, `EXAM_TASKS_DETAILED_ANALYSIS.md`, `EXAM_WORK_PLAN.md` |
| Output | Opening thesis in `EXAM_FINAL_ANSWER_DRAFT.md` |
| Dependencies | None |
| Risk | Medium: weak thesis makes final answer fragmented |

Tasks:

- Define the single through-line of the answer.
- State that the solution is a layered, reproducible, historically correct DWH.
- Name the main design pillars: RAW lineage, STG validation/dedup, DDS keys/history, MART reporting, DQ/trust.

Acceptance criteria:

- Final draft has an intro paragraph before Task 1.
- Intro does not overpromise implementation; it frames the architecture answer.
- It mentions history, lineage, idempotency, and trust.

### EXAM-01: TripMate Layered DWH Objects

| Field | Value |
|---|---|
| Status | DONE |
| Lead | DWH Architect |
| Inputs | Task 1 prompt, course notes, detailed analysis section 4 |
| Output | Task 1 object/table inventory in final draft |
| Dependencies | EXAM-00 |
| Risk | High: Task 1 carries the most points and drives other tasks |

Tasks:

- Define layers: control/metadata, RAW/ODS, STG, DDS, MART.
- List required objects in each layer.
- Describe the purpose of each object.
- Keep schema detail light, per prompt instruction.

Acceptance criteria:

- City, hotel, booking are all covered.
- Control tables are included.
- DDS is usable by users, not treated as an internal-only layer.
- MART is positioned as reporting support, not the only analytical layer.

### EXAM-02: Hotel History And Partner Flag Logic

| Field | Value |
|---|---|
| Status | DONE |
| Lead | DWH Architect |
| Inputs | Task 1 prompt, EXAM-01 |
| Output | SCD2/history subsection in Task 1 |
| Dependencies | EXAM-01 |
| Risk | High: missing SCD2 breaks the core use case |

Tasks:

- Explain why `partner_flg` cannot be Type 1 only.
- Choose SCD Type 2 or equivalent historical snapshot.
- Explain `valid_from`, `valid_to`, `current_flg`, and change hash conceptually.
- Explain how partner hotel count is calculated historically.

Acceptance criteria:

- Final draft explicitly says current `partner_flg` is insufficient for historical analysis.
- There is an as-of logic for partner count.
- The answer states which date is used or states the assumption.

### EXAM-03: Booking Fact Model And Deduplication

| Field | Value |
|---|---|
| Status | DONE |
| Lead | DWH Architect + dbt/SQL Engineer |
| Inputs | Task 1 prompt, EXAM-01 |
| Output | Booking modeling subsection in Task 1 |
| Dependencies | EXAM-01 |
| Risk | High: duplicates are explicitly mentioned in the prompt |

Tasks:

- Define `fact_booking_event` grain.
- Optionally define `fact_booking_current` for user convenience.
- Explain deterministic deduplication by event key.
- State required ordering fields: event time, update time, version, or sequence.
- Explain invalid/duplicate quarantine or DQ tracking.

Acceptance criteria:

- Final draft does not use unexplained `distinct`.
- Duplicate handling is deterministic.
- Grain is explicit.
- Current state and event history are not confused.

### EXAM-04: ETL Methods And Idempotency

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Data Ingestion Engineer + dbt/SQL Engineer + Airflow Orchestration Engineer |
| Inputs | EXAM-01..03 |
| Output | ETL methods subsection in Task 1 |
| Dependencies | EXAM-01, EXAM-02, EXAM-03 |
| Risk | Medium-high: method mismatch weakens the architecture |

Tasks:

- Map each transition to a preferred load method.
- RAW: append-only with file metadata.
- STG: delete+insert per batch or temp table swap.
- DDS city: upsert or SCD2 if justified.
- DDS hotel: SCD2 merge.
- DDS booking event: insert new deduplicated events.
- DDS booking current: upsert latest state.
- MART: incremental or delete+insert for affected windows.
- Add idempotency mechanisms: batch id, file registry, constraints, watermarks.

Acceptance criteria:

- Every layer transition has a method.
- Rerun behavior is described.
- The answer includes control/file registry concepts.

### EXAM-05: S3 Delivery And Data Contract

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Data Quality/Governance Agent |
| Inputs | Task 2 prompt, EXAM-01..04 |
| Output | Task 2 final answer section |
| Dependencies | EXAM-01..04 |
| Risk | Medium: answer may become generic if not tied to risks |

Tasks:

- State that S3 is acceptable, but delivery process must be formalized.
- Require immutable dated/batch prefixes.
- Require `_SUCCESS` or manifest.
- Require checksums, row counts, schema version, extract timestamp.
- Require booking event id/version/order fields.
- Require delete/disappearance semantics for full snapshots.
- Require retention, SLA, late data policy.

Acceptance criteria:

- Each requested fix maps to a DWH risk.
- The answer does not simply say “use S3 better”.
- Booking-specific requirements are present.

### EXAM-06: Tooling Matrix

| Field | Value |
|---|---|
| Status | DONE |
| Lead | dbt/SQL Engineer + Airflow Orchestration Engineer |
| Inputs | Task 3 prompt, EXAM-04 |
| Output | Task 3 final answer section |
| Dependencies | EXAM-04 |
| Risk | Medium: common error is mixing tool responsibilities |

Tasks:

- Define Airflow role: orchestration, schedules, retries, dependencies, alerts.
- Define Python role: S3 ingestion and RAW loading.
- Define dbt role: SQL models, snapshots, tests, docs, lineage.
- Define BI/DataLens role: reporting dashboards over marts.
- Optionally define ClickHouse role: fast serving for aggregate marts.

Acceptance criteria:

- dbt is not described as S3 ingestion tool.
- Airflow is not described as the transformation engine.
- BI is not described as the core DWH transformation layer.
- Tools are applied to the TripMate flow, not listed abstractly.

### EXAM-07: Second Source Architecture

| Field | Value |
|---|---|
| Status | DONE |
| Lead | DWH Architect |
| Inputs | Task 4 prompt, EXAM-01, EXAM-02, EXAM-03 |
| Output | Task 4 final answer section |
| Dependencies | EXAM-01..03 |
| Risk | High: multi-source integration is conceptually dense |

Tasks:

- State that source IDs cannot be DWH enterprise IDs.
- Add source-specific RAW/STG for the new source.
- Add canonical STG if useful.
- Add `source_system_cd`.
- Add source-to-retained-key mapping tables.
- Add conformed city/hotel/user/booking dimensions/facts.
- Add MDM/golden record rules.
- Update marts and DQ processes.
- List integration risks.

Acceptance criteria:

- The answer rejects direct append by source IDs.
- Mapping tables and retained keys are present.
- User data and privacy risk are acknowledged.
- Risks are concrete, not generic.

### EXAM-08: Trust And DWH Operations

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Data Quality/Governance Agent |
| Inputs | Task 5 prompt, course notes, previous sections |
| Output | Task 5 final answer section |
| Dependencies | EXAM-01..07 recommended |
| Risk | Medium: answer can become too narrow if it only says “add tests” |

Tasks:

- State that trust can be restored.
- Define automated DQ checks.
- Define reconciliation with source totals.
- Define freshness/SLA monitoring.
- Define lineage, docs, glossary.
- Define ownership/stewardship.
- Define incident process.
- Define certified marts and DQ dashboard.

Acceptance criteria:

- The answer is process-based, not a one-time manual check.
- It includes both technical and organizational measures.
- It is concise enough for a 1-point task but complete.

### EXAM-09: Final Answer Assembly

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Product/Exam Lead |
| Inputs | EXAM-00..08 |
| Output | Complete `docs/EXAM_FINAL_ANSWER_DRAFT.md` |
| Dependencies | EXAM-00..08 |
| Risk | Medium: independently good sections may not form one answer |

Tasks:

- Assemble sections in task order.
- Remove duplications.
- Ensure terminology is consistent.
- Ensure task 2/3/4/5 refer back to task 1 where useful.
- Add a short conclusion.

Acceptance criteria:

- Full draft has all five tasks.
- The text is coherent and not contradictory.
- It can be read standalone.

### EXAM-10: Scoring Review

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Product/Exam Lead + Reviewers |
| Inputs | Final answer draft, scoring checklist |
| Output | Updated `docs/EXAM_SCORING_CHECKLIST.md` |
| Dependencies | EXAM-09 |
| Risk | Medium: missing prompt subpoints may cost easy points |

Tasks:

- Check each task against prompt requirements.
- Mark each checklist item `OK`, `FIX`, or `N/A`.
- Add evidence references to final draft sections.
- Identify final edits.

Acceptance criteria:

- No `FIX` remains without explicit acceptance.
- Critical red flags are absent.

### EXAM-11: Final Editing And Release Readiness

| Field | Value |
|---|---|
| Status | DONE |
| Lead | Release/Packaging Agent + Security/Privacy Reviewer |
| Inputs | Final draft, checklist, review protocol |
| Output | Clean final draft ready for sharing |
| Dependencies | EXAM-10 |
| Risk | Low-medium: formatting and accidental leakage |

Tasks:

- Check markdown readability.
- Check no raw secrets are present.
- Check final answer is not overloaded with implementation-only detail.
- Update README if final answer becomes a core artifact.
- Package if requested.

Acceptance criteria:

- Secret scan passes.
- Final answer has no TODO placeholders.
- Handoff summary is ready.

## 5. Next-Step Start Point

Recommended next command for the next Codex session/user instruction:

```text
Начни реализацию EXAM-00..EXAM-04: заполни docs/EXAM_FINAL_ANSWER_DRAFT.md по задаче 1, используя EXAM_EXECUTION_BACKLOG.md, EXAM_DECISION_LOG.md и EXAM_SCORING_CHECKLIST.md.
```
