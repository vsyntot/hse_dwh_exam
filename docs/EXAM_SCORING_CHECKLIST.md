# Exam Scoring Checklist

Purpose: checklist for reviewing `docs/EXAM_FINAL_ANSWER_DRAFT.md` before final handoff.

Status values:

| Status | Meaning |
|---|---|
| `TODO` | Not checked or not yet written |
| `OK` | Covered in final draft |
| `FIX` | Present but insufficient or inconsistent |
| `N/A` | Intentionally not applicable |

## Summary

| Task | Points | Status | Reviewer | Notes |
|---|---:|---|---|---|
| Task 1 | 3 | OK | DWH Architect | Drafted in `EXAM_FINAL_ANSWER_DRAFT.md`, sections 1.1-1.7 |
| Task 2 | 2 | OK | Data Quality/Governance Agent | Drafted in `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 |
| Task 3 | 2 | OK | dbt/SQL + Airflow | Drafted in `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 |
| Task 4 | 2 | OK | DWH Architect | Drafted in `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 |
| Task 5 | 1 | OK | Data Quality/Governance Agent | Drafted in `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 |
| Whole answer | 10 | OK | Product/Exam Lead | All checklist groups covered |

## Task 1 Checklist: TripMate DWH

| Check | Status | Evidence In Final Draft | Notes |
|---|---|---|---|
| Mentions relational multilayer DWH | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, intro and 1.1 | `S3 -> RAW/ODS -> STG -> DDS -> MART/BI` |
| Defines RAW/ODS layer | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.1 and 1.2 | Append-only source lineage |
| Defines STG layer | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.1 and 1.2 | Validation, normalization, dedup |
| Defines DDS layer | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.1 and 1.2 | Dimensions, facts, SCD2 |
| Defines MART/BI layer | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.1 and 1.2 | Reporting aggregates |
| Includes control/batch/file registry objects | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2 and 1.7 | `etl.load_batch`, `etl.file_registry`, `etl.dq_issue` |
| Lists objects for city | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2 | RAW, STG, DDS city |
| Lists objects for hotel | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2 and 1.4 | RAW, STG, SCD2 DDS hotel |
| Lists objects for booking | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2 and 1.5 | RAW, STG, event/current facts |
| Explains purpose of each table/object group | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2 | Purpose table filled |
| Uses DWH keys and source lineage | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.3 | `batch_id`, `source_system_cd`, source and surrogate keys |
| Preserves hotel `partner_flg` history with SCD2/equivalent | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.4 | SCD2 fields and load logic |
| Explains why Type 1-only hotel is insufficient | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.4 | Historical reports would be wrong |
| Defines booking event fact grain | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.5 | One deduplicated booking change event |
| Includes booking business attributes from prompt | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.5 and 1.7 | User, destination, trip dates, status, amount, currency |
| Prevents booking overcount from event fact | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.5 and 1.6 | Separates `booking_count` from `booking_event_count` |
| Handles duplicate booking event keys deterministically | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.5 | `row_number()` order, conflicts to DQ |
| Provides optional current booking state if useful | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2 and 1.5 | `dds.fact_booking_current` |
| Explains historical/as-of partner hotel count | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.4 | As-of `report_dt` logic |
| Connects bookings to partner hotel count by city/date | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.4 and 1.6 | Join by `destination_city_rk` and selected analysis date |
| Clarifies SCD2 validity date source and granularity | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.4 | Snapshot business date/extract timestamp, not `processed_dttm`; exact event-time only with source timestamp |
| Handles city disappearance from full snapshot | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.2, 1.6, 1.7 | Deactivate/close, do not physically delete referenced DDS city |
| Maps ETL methods between layers | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.6 | Transition/method table filled |
| Describes idempotent rerun behavior | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.7 | `batch_id`, file registry, unique constraints |
| Mentions DQ checks | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, 1.7 | File, city, hotel, booking, RI checks |

Red flags:

- only three tables are proposed;
- `partner_flg` is overwritten without history;
- booking duplicates are removed with unexplained `distinct`;
- no ETL methods are named;
- no batch/file metadata is mentioned.

## Task 2 Checklist: S3 Delivery

| Check | Status | Evidence In Final Draft | Notes |
|---|---|---|---|
| Says S3 itself is acceptable | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Direct position stated |
| Says delivery process must be changed/formalized | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Contractual, atomic, auditable delivery |
| Requires immutable dated/batch prefixes | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Immutable batch prefixes row |
| Requires atomic readiness marker or manifest | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | `_SUCCESS` or `manifest.json` |
| Requires checksums and row counts | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Manifest/reconciliation rows |
| Requires schema version/data contract | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Data contract row |
| Requires extract timestamp/batch id | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Manifest includes extract timestamp and batch |
| Requires booking event id/version/order fields | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Booking event semantics row |
| Clarifies current overwrite vs target immutable batch process | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 1 and Task 2 | Object metadata/immutable RAW copy now, mandatory manifest/checksum/row count as target |
| Requires delete/disappearance semantics for snapshots | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Full snapshot semantics row |
| Requires retention/backfill policy | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Retention and backfill rows |
| Requires SLA and late data/correction policy | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | SLA, late data, backfill row |
| Connects each fix to risk | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 2 | Risk column in table |

Red flags:

- answer says no changes are needed;
- focuses only on CSV format;
- ignores booking duplicate/order semantics;
- ignores overwrite/replay risk.

## Task 3 Checklist: Tools

| Check | Status | Evidence In Final Draft | Notes |
|---|---|---|---|
| Airflow selected for orchestration | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | DAG, retries, SLA, alerts |
| Python/S3/DB connector selected for ingestion | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | Python/boto3/DB connector for S3 -> RAW |
| dbt selected for SQL transformations | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | STG, DDS, MART models |
| dbt tests/docs/snapshots are mentioned | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | Tests, docs, lineage, snapshots/SCD2 |
| DataLens/BI selected for reports/dashboards | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | BI over MART/certified DDS |
| No non-core serving tool distracts from relational DWH answer | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | ClickHouse removed from final answer |
| Tool choices are tied to TripMate pipeline | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | Pipeline stages named |
| Tool responsibilities are not mixed | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 3 | Explicit separation section |

Red flags:

- dbt is described as reading S3 files;
- Airflow is described as the transformation engine;
- BI tool is used as the place for core DWH logic.

## Task 4 Checklist: New Source

| Check | Status | Evidence In Final Draft | Notes |
|---|---|---|---|
| Identifies source-specific ID problem | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Source id is not enterprise id |
| Adds source-specific RAW/STG | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Separate RAW/STG for source2 |
| Adds canonical normalization layer or equivalent | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Canonical STG/normalization |
| Uses `source_system_cd` | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Key table includes it |
| Uses retained/surrogate DWH keys | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | `city_rk`, `hotel_rk`, `user_rk`, `booking_rk` |
| Adds source-to-DWH mapping tables | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | `mdm.source_*_xref` tables |
| Defines conformed city/hotel/user/booking entities | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | DDS conformed entities |
| Mentions MDM/golden record/survivorship rules | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | `mdm.match_rule`, golden record |
| Updates facts and marts | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Facts/marts section |
| Updates DQ and loading processes | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Loading changes and DQ dashboard |
| Lists concrete risks | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Risk table |
| Mentions user/privacy risk | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 4 | Privacy row and user xref |

Red flags:

- new source is appended directly by its own IDs;
- no mapping/conformed dimensions;
- risks are generic and not tied to identifiers/semantics.

## Task 5 Checklist: Trust

| Check | Status | Evidence In Final Draft | Notes |
|---|---|---|---|
| Directly says trust can be restored | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Direct opening sentence |
| Adds automated DQ checks | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Automated DQ row |
| Adds reconciliation with source/control totals | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Reconciliation row |
| Adds freshness/SLA monitoring | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Freshness/SLA row |
| Adds lineage | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Lineage row |
| Adds glossary/metric definitions | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Glossary and metric definitions row |
| Adds ownership/stewardship | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Ownership row |
| Adds incident process/postmortems | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Incident process row |
| Adds certified marts or trusted datasets | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | Certified marts row |
| Adds user communication/visibility | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Task 5 | DQ dashboard and known issues |

Red flags:

- answer proposes only manual checks;
- answer says users should just trust the team;
- answer ignores lineage and ownership.

## Whole Answer Checklist

| Check | Status | Evidence | Notes |
|---|---|---|---|
| All five tasks have sections | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, Tasks 1-5 | All prompts answered |
| Answer uses course terminology | OK | `EXAM_FINAL_ANSWER_DRAFT.md` | RAW/ODS, STG, DDS, MART, SCD2, facts, marts, DQ |
| Answer is internally consistent | OK | `EXAM_FINAL_ANSWER_DRAFT.md` | Same layered architecture reused across tasks |
| Architecture diagrams are embedded | OK | `EXAM_FINAL_ANSWER_DRAFT.md`, `docs/diagrams/*.puml` | Layered DWH, DDS model, multi-source extension, DQ/trust loop |
| No raw secrets or local endpoints needed | OK | Secret scan and document review | No `.env` values required |
| No TODO placeholders remain in final answer | OK | `EXAM_FINAL_ANSWER_DRAFT.md` | Checked with `rg TODO` |
| No excessive DDL detail | OK | `EXAM_FINAL_ANSWER_DRAFT.md` | Conceptual fields only, no full DDL dump |
| Final answer can be read standalone | OK | `EXAM_FINAL_ANSWER_DRAFT.md` | Intro, task sections, conclusion present |
