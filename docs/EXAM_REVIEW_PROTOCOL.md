# Exam Review Protocol

Purpose: define the review process for `docs/EXAM_FINAL_ANSWER_DRAFT.md`.

Inputs:

- `docs/EXAM_FINAL_ANSWER_DRAFT.md`
- `docs/EXAM_SCORING_CHECKLIST.md`
- `docs/EXAM_DECISION_LOG.md`
- `docs/EXAM_TASKS_DETAILED_ANALYSIS.md`

## 1. Review Order

Perform reviews in this order:

1. Content coverage review.
2. Architecture review.
3. Tooling review.
4. Governance/trust review.
5. Final readability and safety review.

Do not do final editing before the architecture and scoring checks are done. Otherwise wording polish may hide structural gaps.

## 2. Content Coverage Review

Reviewer: Product/Exam Lead.

Checklist:

- Each of the five tasks has a visible section.
- Task 1 answers all four requested bullets from the prompt.
- Task 2 directly answers whether S3 delivery should change.
- Task 3 maps tools to stages and explains usage.
- Task 4 names layers, tables/processes, marts, and risks.
- Task 5 directly answers whether trust can be restored.

Output:

- update `docs/EXAM_SCORING_CHECKLIST.md` statuses;
- list missing sections as `FIX`.

## 3. Architecture Review

Reviewer: DWH Architect.

Checklist:

- RAW/STG/DDS/MART responsibilities are correct.
- RAW is append-only and preserves lineage.
- STG handles validation, typing, and deduplication.
- DDS has facts/dimensions and usable keys.
- Hotel `partner_flg` history is preserved.
- Booking event grain is explicit.
- Partner count uses historical/as-of logic.
- Multi-source design uses mapping and retained keys.

Architecture red flags:

- source IDs used as enterprise DWH keys;
- current hotel flag used for historical reports;
- no fact grain;
- no idempotency/rerun story.

## 4. Tooling Review

Reviewer: dbt/SQL Engineer + Airflow Orchestration Engineer.

Checklist:

- Airflow is orchestration only.
- Python/S3/DB connector handles ingestion.
- dbt handles transformations, tests, docs, snapshots/incremental models.
- BI/DataLens consumes marts and does not own core transformations.
- Optional ClickHouse is scoped as serving/BI acceleration, not contradictory to relational DWH requirement.

Tooling red flags:

- dbt reads S3 files directly;
- Airflow contains main SQL business logic;
- BI dashboards define inconsistent business metrics.

## 5. Governance And Trust Review

Reviewer: Data Quality/Governance Agent.

Checklist:

- Data contract requirements are concrete.
- DQ rules cover uniqueness, validity, relationships, completeness, freshness.
- Reconciliation is included.
- SLA/freshness is included.
- Lineage and glossary are included.
- Ownership and incident process are included.
- Multi-source risks include semantic and privacy risks.

Governance red flags:

- trust answer is only “add tests”;
- no source contract;
- no ownership;
- no incident handling.

## 6. Readability And Safety Review

Reviewer: Release/Packaging Agent + Security/Privacy Reviewer.

Checklist:

- No raw `.env` values.
- No unnecessary local endpoints or credentials.
- No TODO placeholders.
- Markdown tables render clearly.
- The answer is detailed but not a full production spec.
- The final text can be copied into a submission document.

Suggested local checks:

```bash
rg -n "TODO|FIXME|<TBD>|TBD" docs/EXAM_FINAL_ANSWER_DRAFT.md
python3 -m json.tool monakhov_exam.ipynb >/dev/null
uv sync --locked --extra dbt --dev
docker compose -f docker-compose.local.yml config --quiet
```

Secret scan should be run before packaging or sharing.

## 7. Review Decision Rules

| Finding Type | Required Action |
|---|---|
| Critical architecture error | Fix before final handoff |
| Missing prompt bullet | Fix before final handoff |
| Tool role confusion | Fix before final handoff |
| Minor wording issue | Fix if time permits |
| Extra detail | Trim if it reduces clarity |
| Unsupported assumption | Move to assumption statement or decision log |

## 8. Final Approval Note Template

```markdown
# Final Review Note

Reviewed draft: `docs/EXAM_FINAL_ANSWER_DRAFT.md`

Reviews completed:
- [ ] Content coverage
- [ ] Architecture
- [ ] Tooling
- [ ] Governance/trust
- [ ] Readability/safety

Remaining risks:
- ...

Final status:
- READY | NEEDS_FIXES
```
