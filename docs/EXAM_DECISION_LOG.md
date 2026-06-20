# Exam Decision Log

Purpose: record the architectural assumptions and decisions that should remain consistent across the final answer.

Status values:

| Status | Meaning |
|---|---|
| `Proposed` | Default recommendation, still reviewable |
| `Accepted` | Should be used in final answer |
| `Revised` | Replaced by a newer decision |
| `Rejected` | Explicitly not used |

## DEC-001: Use Layered DWH Architecture

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 3, Task 4, Task 5 |
| Decision | Use `S3 -> RAW/ODS -> STG -> DDS -> MART/BI` as the core architecture. |
| Rationale | Prompt explicitly says multilayer architecture and users can query DDS. Course notes define these layers. |
| Consequence | Final answer must not collapse the solution into only three source-shaped tables. |

## DEC-002: Use Append-Only RAW With Lineage

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 2, Task 5 |
| Decision | RAW tables store source rows append-only with batch/file lineage and load timestamp. |
| Rationale | Needed for audit, rerun, debugging, and trust. |
| Consequence | Include `batch_id`, `source_file_path`, `processed_dttm`, row/file metadata conceptually. |

## DEC-003: Model Hotel As SCD Type 2 Or Equivalent History

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 4 |
| Decision | Hotel dimension must preserve history for `partner_flg`, preferably SCD Type 2. |
| Rationale | `partner_flg` changes over time and reports depend on historical partner hotel counts. |
| Consequence | A Type 1-only hotel table is not sufficient for the final answer. |

## DEC-004: Use Booking Event Fact Plus Optional Current-State Fact

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 4 |
| Decision | Store booking changes as an event fact and optionally provide a current-state fact for easier analytics. |
| Rationale | Prompt says each change arrives as a separate row; users may need both history and latest status. |
| Consequence | Final answer must define fact grain and avoid confusing events with current state. |

## DEC-005: Deduplicate Booking Events Deterministically

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 2 |
| Decision | Booking duplicates must be handled by event key plus deterministic ordering/version semantics. |
| Rationale | Prompt explicitly says duplicates can appear by event key. |
| Consequence | Final answer should request event id/version/order fields from source in task 2. |

## DEC-006: Use Control Tables For Batch And File Processing

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 2, Task 5 |
| Decision | Include `etl.load_batch`, `etl.file_registry`, and DQ/issue tracking conceptually. |
| Rationale | Needed for idempotency, rerun, lineage, and operational trust. |
| Consequence | Task 1 table list should include control/metadata objects. |

## DEC-007: Treat S3 As Acceptable But Current Delivery As Insufficient

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 2 |
| Decision | Do not reject S3; require formal immutable batch delivery with manifest and contract. |
| Rationale | The risk is overwrite/ambiguity, not S3 itself. |
| Consequence | Task 2 answer should say the process must be changed/formalized. |

## DEC-008: Separate Tool Responsibilities

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 3 |
| Decision | Use Airflow for orchestration, Python/S3/DB libraries for ingestion, dbt for transformations/tests/docs, BI/DataLens for reporting, optional ClickHouse for serving marts. |
| Rationale | Matches course concepts and avoids tool-role confusion. |
| Consequence | Do not describe dbt as S3 ingestion or Airflow as business SQL engine. |

## DEC-009: Prepare For Multi-Source With Source Lineage And Mapping

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 1, Task 4 |
| Decision | Use `source_system_cd`, source business key, retained/surrogate DWH key, and source-to-DWH mapping tables. |
| Rationale | Task 4 adds another source with different identifiers. |
| Consequence | Task 4 answer must reject direct append by source IDs. |

## DEC-010: Trust Requires Continuous Evidence

| Field | Value |
|---|---|
| Status | Accepted |
| Applies To | Task 5 |
| Decision | Restore user trust through DQ checks, reconciliation, freshness/SLA, lineage, glossary, ownership, incident process, and certified marts. |
| Rationale | One-time manual checks do not create sustainable trust. |
| Consequence | Task 5 should include technical and organizational measures. |

## Open Assumptions To Confirm While Writing

| Assumption | Default | Where It Matters |
|---|---|---|
| Analysis date for partner count | Booking creation/change event date | Task 1 |
| City history strategy | Type 1 acceptable unless city attributes matter historically | Task 1 |
| ClickHouse mention | Optional serving layer only | Task 3 |
| DDL detail level | Conceptual fields only, no full DDL | Task 1 |
| Final answer length | Detailed but not production-spec length | All tasks |
