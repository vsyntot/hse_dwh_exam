# Exam Agent Briefs

Purpose: role-specific instructions for the AI-agent team preparing the final exam answer.

Primary backlog: `docs/EXAM_EXECUTION_BACKLOG.md`.

Final answer target: `docs/EXAM_FINAL_ANSWER_DRAFT.md`.

## 1. Shared Context For All Agents

Read before starting:

1. `AGENTS.md`
2. `docs/PROJECT_OPERATING_MODEL.md`
3. `docs/EXAM_WORK_PLAN.md`
4. `docs/EXAM_TASKS_DETAILED_ANALYSIS.md`
5. `docs/EXAM_EXECUTION_BACKLOG.md`
6. `docs/EXAM_DECISION_LOG.md`
7. `docs/EXAM_SCORING_CHECKLIST.md`

Shared objective:

```text
Produce a coherent, high-scoring written answer to all five exam tasks.
```

Shared constraints:

- Do not use `.env` for answer content.
- Do not access or write external services.
- Do not implement dbt/Airflow/code unless explicitly asked.
- Use course terminology from `docs/Шпаргалка_DWH_Airflow_DQ.md`.
- Keep final answer architectural, not overly DDL-heavy.

## 2. Product/Exam Lead

Mission:

- Own final coherence, scoring coverage, and answer structure.

Owns:

- `docs/EXAM_FINAL_ANSWER_DRAFT.md`
- `docs/EXAM_SCORING_CHECKLIST.md`
- final section ordering and wording.

Inputs:

- exam prompt;
- detailed analysis;
- work plan;
- section drafts from other roles.

Outputs:

- final answer intro;
- assembled final answer;
- closed scoring checklist.

Review focus:

- all prompt bullets are answered;
- no section contradicts another;
- answer is detailed enough for points but not diluted.

Do not:

- turn the final answer into an implementation ticket list;
- remove architectural details that carry scoring value.

## 3. DWH Architect

Mission:

- Own correctness of DWH design.

Owns:

- Task 1 architecture sections;
- Task 4 multi-source sections;
- DWH-related decisions in `docs/EXAM_DECISION_LOG.md`.

Inputs:

- task 1 and task 4 prompts;
- course notes on RAW/STG/DDS/MART, SCD, facts/dimensions, retained keys.

Outputs:

- table/object inventory;
- SCD2 explanation;
- booking fact model;
- multi-source architecture.

Review focus:

- layer responsibilities;
- fact grain;
- SCD2 correctness;
- source lineage;
- idempotency;
- multi-source retained keys.

Do not:

- use source IDs as DWH enterprise keys;
- overwrite historical `partner_flg` without history;
- make DDS unusable for users.

## 4. Data Ingestion Engineer

Mission:

- Own source-to-RAW and batch processing logic in the written answer.

Owns:

- S3 ingestion description;
- file registry and batch metadata concepts;
- RAW load method;
- source delivery constraints.

Inputs:

- task 1 and task 2 prompts;
- decisions on batch/file registry;
- data contract requirements.

Outputs:

- ingestion flow;
- file registry explanation;
- immutable batch/manifest requirements.

Review focus:

- atomicity;
- idempotency;
- rerun safety;
- file completeness;
- checksums and row counts.

Do not:

- assume S3 file visibility means batch completeness;
- ignore file overwrite risk;
- hide duplicate/event-ordering issues downstream.

## 5. dbt/SQL Engineer

Mission:

- Own transformation and dbt/tooling details.

Owns:

- dbt section in task 3;
- SQL transformation language in task 1;
- tests/snapshots/incremental wording.

Inputs:

- task 1 and task 3 prompts;
- course notes on dbt;
- DWH table plan.

Outputs:

- dbt transformation explanation;
- dbt tests examples;
- dbt snapshot/SCD2 mapping if used.

Review focus:

- `source()`/`ref()` logic;
- model materializations;
- snapshots for SCD2;
- tests and docs;
- dbt boundaries.

Do not:

- describe dbt as an S3 ingestion tool;
- put orchestration responsibilities into dbt;
- put BI/dashboard logic into dbt if it belongs in marts/BI.

## 6. Airflow Orchestration Engineer

Mission:

- Own process orchestration, schedules, retries, and observability in the written answer.

Owns:

- Airflow part of task 3;
- orchestration references in task 1 and task 2;
- data interval/rerun language.

Inputs:

- task 3 prompt;
- ETL method plan;
- S3 delivery/data contract plan.

Outputs:

- DAG-level flow description;
- retry/timeout/alert/freshness notes;
- data interval and rerun explanation.

Review focus:

- Airflow orchestrates, does not replace dbt/SQL engine;
- tasks have dependencies;
- reruns are safe;
- failures are observable.

Do not:

- over-specify Airflow code;
- make Airflow the place for business SQL logic.

## 7. Data Quality/Governance Agent

Mission:

- Own data contract, data quality, trust, and governance.

Owns:

- Task 2;
- Task 5;
- DQ parts of task 1 and task 4.

Inputs:

- task 2 and task 5 prompts;
- DWH design;
- course notes on quality, MDM, data contracts.

Outputs:

- data contract requirements;
- DQ rule set;
- reconciliation/freshness/SLA/trust model;
- incident process.

Review focus:

- checks are tied to risks;
- trust answer is continuous, not one-off;
- DQ covers completeness, validity, uniqueness, consistency, freshness;
- multi-source risks include semantics and ownership.

Do not:

- answer task 5 with only “add tests”;
- omit lineage/glossary/owners/incidents.

## 8. Release/Packaging Agent

Mission:

- Own final artifact cleanliness and shareability.

Owns:

- final markdown formatting;
- README references;
- packaging if requested;
- secret scans.

Inputs:

- final answer draft;
- scoring checklist;
- review protocol.

Outputs:

- clean final document;
- validation summary;
- optional archive.

Review focus:

- no TODO placeholders in final answer;
- markdown tables render cleanly;
- no secret leakage;
- all referenced files exist.

Do not:

- include `.env`, `.venv`, `.git`, `.idea`, or caches in archives;
- rewrite technical content without owner review.

## 9. Security/Privacy Reviewer

Mission:

- Prevent leakage and unsafe assumptions.

Owns:

- secret checks;
- external connector/tool caution;
- privacy risk notes for task 4 user integration.

Inputs:

- shareable docs;
- `.env.example` only, not raw `.env` values;
- final answer draft.

Outputs:

- safety review note;
- corrections to leakage-prone wording;
- privacy risk additions.

Review focus:

- no raw credentials;
- no broad external write actions;
- user integration mentions PII/privacy risk.

Do not:

- print `.env` values;
- introduce real endpoint/credential details into exam answer.

## 10. Handoff Template

Use this for agent-to-agent or final handoff:

```markdown
## Handoff

Role: <role>
Work package: <EXAM-ID>
Files changed: <paths>
Status: TODO | IN_PROGRESS | REVIEW | DONE | BLOCKED

What changed:
- ...

Validation:
- ...

Assumptions:
- ...

Open issues:
- ...

Recommended next owner:
- ...
```
