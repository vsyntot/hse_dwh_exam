# Detailed Analysis Of Exam Tasks 2026

Source document: `Экзамен по курсу Базы данных и хранилища данных 2026.docx`.

Supporting course notes: `docs/Шпаргалка_DWH_Airflow_DQ.md`.

This is an analysis artifact, not the final exam answer. It explains what each task is testing, which requirements are explicit or hidden, where the traps are, and what a strong answer should contain.

## 1. Executive Summary

The exam is one connected DWH architecture case, not five independent questions.

The core scenario:

```text
TripMate S3 files -> relational DWH -> DDS available to users -> user-built marts/reports
```

The core design challenge is historical correctness. The task intentionally combines:

- full snapshots for city and hotel;
- changing `partner_flg` on hotels;
- event-style booking changes;
- duplicates in booking events;
- users building their own DDS-based marts;
- future integration of a second source with different identifiers.

A high-scoring answer must show that the DWH is not just a set of three loaded tables. It must show layered storage, lineage, idempotent loading, deduplication, SCD/history, source contracts, tool separation, multi-source integration, and data trust mechanisms.

## 2. Task Map

| Task | Points | Main Question | Real Competency Tested |
|---|---:|---|---|
| 1 | 3 | How to load TripMate from S3 into relational DWH | Layered DWH design, SCD, facts/dimensions, ETL methods, idempotency |
| 2 | 2 | Should S3 delivery be changed | Data contracts, batch delivery safety, source risks |
| 3 | 2 | Which tools to use for ETL and reporting | Correct tool boundaries: Airflow, Python, dbt, BI |
| 4 | 2 | What changes when a second source appears | Multi-source DWH, conformed dimensions, retained keys, MDM/mapping |
| 5 | 1 | How to restore user trust | DQ, lineage, freshness, ownership, incident management |

Total: 10 points.

## 3. Cross-Cutting Themes

These concepts should appear across the full answer.

| Theme | Why It Matters |
|---|---|
| RAW/STG/DDS/MART | The statement explicitly says layered architecture and DDS access |
| Full snapshot vs event changes | City/hotel and booking need different ingestion/load methods |
| SCD Type 2 | `partner_flg` changes over time and historical analytics depends on it |
| Booking deduplication | Duplicates by event key are explicitly stated |
| Idempotent reruns | Daily files and ETL failures require safe reprocessing |
| Batch metadata | Needed for lineage, audit, rerun, file tracking |
| Data contract | Current S3 overwrite behavior is not enough for reliable analytics |
| Source lineage | Needed now for audit and later for task 4 multi-source integration |
| Retained/surrogate keys | Source IDs are not stable enough for DWH-level integration |
| Data quality and trust | Task 5 asks directly about user distrust |

## 4. Task 1 - TripMate Data Warehouse

### 4.1 What The Task Explicitly Says

TripMate sends daily files to S3.

Entities:

| Entity | Statement Facts |
|---|---|
| `tripmate_city` | List of cities. Source may fully overwrite current state in S3. Each city has a unique key. |
| `tripmate_hotel` | List of hotels. Source sends full actual snapshot and overwrites current dictionary state. Each hotel has a unique key. Each hotel belongs to a city. `partner_flg` can change over time. |
| `tripmate_booking` | Booking events with destination, trip dates, booking status, and cost. Duplicates can appear by event key. Each change arrives as a separate row. |

Target DWH facts:

- relational DBMS;
- multilayer architecture;
- users can query DDS directly;
- one use case is analysis of bookings by number of partner hotels in a city;
- partner hotel count changes over time;
- TripMate is the only source for these city and booking data in task 1.

The answer must include:

- database objects to create;
- purpose of each table;
- DWH-specific structural features;
- ETL procedures between tables and preferred loading method.

### 4.2 What The Task Is Really Testing

The task checks whether the respondent can turn different source patterns into proper DWH structures.

| Source Pattern | Required DWH Thought |
|---|---|
| Full city snapshot | Full snapshot ingestion, possibly Type 1 or Type 2 dimension |
| Full hotel snapshot with changing `partner_flg` | SCD Type 2 or historical snapshot is required |
| Booking change events | Event fact plus optional current-state fact |
| Duplicate booking event keys | STG deduplication and unique constraints |
| DDS used directly by users | DDS must be understandable and historically correct |
| Analysis by partner hotel count over time | Need as-of joins or precomputed city/date partner-count snapshot |

The most important hidden requirement: historical reports must use the number of partner hotels that was valid at the booking/trip date, not the current number of partner hotels.

### 4.3 High-Scoring Architecture

Preferred layered flow:

```text
S3 TripMate files
  -> RAW/ODS: immutable file rows with lineage
  -> STG: typed, deduplicated, validated batch views/tables
  -> DDS: conformed facts/dimensions with keys and history
  -> MART/BI: aggregated reporting tables
```

Recommended objects:

| Layer | Object | Purpose |
|---|---|---|
| Control | `etl.load_batch` | One row per ETL run or source batch: status, timestamps, counts, error text |
| Control | `etl.file_registry` | S3 file path, checksum, size, discovered time, batch id, processing status |
| Control | `etl.dq_issue` | Rejected rows or DQ violations with rule code and batch id |
| RAW | `raw.tripmate_city_raw` | Append-only raw city rows from each file |
| RAW | `raw.tripmate_hotel_raw` | Append-only raw hotel rows from each file |
| RAW | `raw.tripmate_booking_raw` | Append-only raw booking change rows from each file |
| STG | `stg.tripmate_city_snapshot` | Clean typed city snapshot for one batch |
| STG | `stg.tripmate_hotel_snapshot` | Clean typed hotel snapshot for one batch, one row per source hotel key |
| STG | `stg.tripmate_booking_change` | Clean deduplicated booking changes for one batch |
| DDS | `dds.dim_city` | City dimension with DWH key and source lineage |
| DDS | `dds.dim_hotel_scd2` | Hotel dimension with SCD Type 2 history for `partner_flg` and relevant attributes |
| DDS | `dds.fact_booking_event` | Transactional fact of booking changes/events |
| DDS | `dds.fact_booking_current` | Optional current-state fact, one row per booking with latest status/cost |
| DDS | `dds.fact_city_partner_hotels_daily` | Optional daily snapshot of partner hotel count per city |
| MART | `mart.dm_booking_partner_hotels_city_daily` | BI-ready aggregate for bookings by city/date/partner hotel count |

### 4.4 Important Table Structure Features

Control tables should contain:

| Field | Why It Matters |
|---|---|
| `batch_id` | Binds files, rows, transformations, tests, and reruns |
| `source_system_cd` | Needed for lineage now and multi-source integration later |
| `source_file_path` | Audit and debugging |
| `file_checksum` | Detect duplicate or changed files |
| `row_count` | Reconciliation with source manifest |
| `status` | Operational visibility |
| `started_at`, `finished_at` | SLA and freshness |
| `error_message` | Incident investigation |

RAW tables should contain:

| Field | Why It Matters |
|---|---|
| `batch_id` | Batch lineage |
| `source_file_path` | File lineage |
| `source_row_num` | Trace row back to file |
| raw business columns or `raw_payload` | Preserve source shape |
| `processed_dttm` | Load time |
| `record_hash` | Change detection and dedup support |

STG tables should contain:

| Field | Why It Matters |
|---|---|
| typed source keys | Avoid stringly typed joins |
| normalized flags/statuses | `partner_flg`, booking status, currencies, dates |
| `event_dttm` or source update timestamp | Required for ordering booking changes |
| `dedup_rank` or dedup logic | Makes duplicate handling explainable |
| `validation_status` | Separates valid and invalid records |

DDS dimensions/facts should contain:

| Feature | Why It Matters |
|---|---|
| surrogate/retained keys such as `city_rk`, `hotel_rk`, `booking_rk` | Source IDs should not be analytical keys |
| `source_system_cd` and source business key | Lineage and future multi-source support |
| `valid_from_dttm`, `valid_to_dttm`, `current_flg` | SCD Type 2 history |
| `processed_dttm`, `batch_id` | Audit and traceability |
| explicit grain | Users query DDS directly, so grain must be clear |
| indexes on keys and validity ranges | Needed for as-of joins and performance |

### 4.5 Entity-Specific Design

#### City

Reasonable options:

| Option | When It Is Acceptable |
|---|---|
| Type 1 dimension | If city attributes are descriptive and historical city changes are not analytically important |
| Type 2 dimension | If city attributes may change and historical reports need as-was attributes |

Because task 1 states TripMate is the only source for city data, mapping complexity is low in task 1. Still, include `source_system_cd` and source key because task 4 adds another source.

Preferred answer: `dds.dim_city` with DWH key, source key, attributes, `processed_dttm`, and possibly SCD fields if city attributes are expected to change.

#### Hotel

Hotel should be SCD Type 2 or equivalent.

Reason:

- `partner_flg` changes over time;
- partner hotel count changes over time;
- bookings must be analyzed against historical partner count.

If `partner_flg` is overwritten as Type 1, historical reports will change retroactively and become wrong.

Recommended `dds.dim_hotel_scd2` properties:

| Field/Rule | Purpose |
|---|---|
| `hotel_rk` | Stable DWH hotel key |
| `source_hotel_id` | TripMate hotel key |
| `city_rk` | City relationship in DDS |
| `partner_flg` | Attribute requiring history |
| `valid_from_dttm`, `valid_to_dttm` | Historical validity |
| `current_flg` | Fast current-state query |
| `attr_hash` | Detect changed attributes between snapshots |
| `deleted_flg` or `active_flg` | Handle hotel disappearance from full snapshot |

#### Booking

Booking is a fact-like event stream.

The task says:

- duplicates can appear by event key;
- each change arrives as a separate row.

This implies:

| Object | Purpose |
|---|---|
| `dds.fact_booking_event` | Preserve deduplicated history of changes |
| `dds.fact_booking_current` | Optional current state for easier user analysis |

Important grain definitions:

| Table | Grain |
|---|---|
| `fact_booking_event` | One deduplicated booking change event |
| `fact_booking_current` | One current row per booking |
| `dm_booking_partner_hotels_city_daily` | One row per report date/city/status/partner-count bucket, depending on metric design |

Booking deduplication must be deterministic. A strong answer should mention that dedup requires an event key and ordering fields such as `event_dttm`, `source_updated_at`, `version_no`, or `sequence_no`.

### 4.6 Partner Hotel Count Logic

The use case is not just “join booking to hotel”. It is “analyze bookings depending on the number of partner hotels in the city”.

Correct historical logic:

```text
For each booking/date/city:
  count hotels in that city where partner_flg = true
  and the hotel SCD2 row was valid at the relevant analysis date.
```

Relevant analysis date should be explicitly chosen:

| Date Choice | Meaning |
|---|---|
| booking creation date | Partner count at time of booking decision |
| trip start date | Partner count at time of trip |
| reporting date | Partner count at reporting snapshot |

Best exam answer: state the assumption. For this wording, booking creation/change event time is the most natural unless the business wants trip-date analysis.

To make DDS user-friendly, add `dds.fact_city_partner_hotels_daily` so users do not need to write complex SCD2 range joins themselves.

### 4.7 ETL Procedures And Preferred Load Methods

| Step | Procedure | Preferred Method |
|---|---|---|
| 1 | Detect and register S3 files | File registry insert/upsert by path/checksum |
| 2 | Load files into RAW | Append-only insert with `batch_id` and file metadata |
| 3 | Build STG city snapshot | Delete+insert for current batch or temp table swap |
| 4 | Build STG hotel snapshot | Delete+insert for current batch, dedup by hotel key |
| 5 | Build STG booking changes | Dedup by event key, reject invalid records |
| 6 | Load `dim_city` | Upsert Type 1 or SCD2 depending on city history requirement |
| 7 | Load `dim_hotel_scd2` | SCD Type 2 merge: close old row, insert new row on attribute change |
| 8 | Load `fact_booking_event` | Insert only new deduplicated events with unique event key |
| 9 | Load `fact_booking_current` | Upsert latest state per booking |
| 10 | Build partner count snapshot | Delete+insert affected dates/cities or incremental rebuild |
| 11 | Build marts | Incremental or delete+insert for affected reporting window |
| 12 | Run DQ checks | dbt tests/SQL checks, fail or quarantine as appropriate |

### 4.8 Data Quality Checks For Task 1

| Check | Applies To | Reason |
|---|---|---|
| `city_id` not null and unique per snapshot | City | Required source key |
| `hotel_id` not null and unique per snapshot | Hotel | Required source key |
| hotel city exists | Hotel | Referential integrity |
| `partner_flg` in allowed values | Hotel | Validity |
| no duplicate accepted booking event key | Booking | Duplicates are stated risk |
| booking dates are valid | Booking | `checkin_date <= checkout_date` or equivalent |
| booking cost non-negative | Booking | Basic validity |
| booking status in accepted set | Booking | Semantic consistency |
| row counts match manifest | All files | Completeness |
| current SCD rows are unique | Hotel | SCD correctness |
| no overlapping SCD validity windows | Hotel | Historical correctness |

### 4.9 Likely Grading Rubric For Task 1

This is an inferred rubric, not an official one.

| Component | Approx. Weight | What To Include |
|---|---:|---|
| Layered objects | 0.6 | RAW, STG, DDS, MART/control objects |
| Table purposes | 0.5 | Clear purpose of each table |
| SCD/history design | 0.6 | Hotel SCD2, historical partner count |
| Booking dedup/fact modeling | 0.5 | Event fact, current state, duplicates |
| ETL methods/idempotency | 0.5 | Append, upsert, delete+insert, file registry, batch id |
| DQ and user-facing DDS | 0.3 | Tests, understandable DDS, lineage |

### 4.10 Common Wrong Answers

| Wrong Answer | Why It Fails |
|---|---|
| “Create city, hotel, booking tables and load CSV daily” | No DWH layers, no history, no idempotency |
| “Truncate and reload all DDS tables daily” | Loses history and breaks users relying on DDS |
| “Use current `partner_flg` for all bookings” | Historical analytics becomes wrong |
| “Remove duplicates with `distinct`” | Not deterministic and may remove real changes |
| “Build only one mart” | Ignores DDS requirement and user-built marts |
| “No control tables needed” | No safe rerun, lineage, or operational audit |

## 5. Task 2 - Meeting With TripMate About S3 Delivery

### 5.1 What The Task Explicitly Asks

Question: Should the S3 sending process be changed? What exactly should be fixed?

This follows task 1. The expected answer should identify risks in source delivery that make the DWH design fragile.

### 5.2 Strong Position

Yes, the process should be changed or at least formalized through a data contract.

The issue is not S3 itself. S3 is acceptable as a landing mechanism. The issue is unsafe delivery semantics:

- full overwrite of current files;
- no explicit immutable batch;
- no manifest or checksum;
- unclear schema evolution;
- unclear event ordering for bookings;
- unclear semantics for deletes/disappearances;
- unclear retention/backfill policy.

### 5.3 Required Fixes

| Area | Required Fix |
|---|---|
| File immutability | Do not overwrite processed files. Publish immutable dated/batch prefixes. |
| Atomic delivery | Use temp prefix plus final manifest or `_SUCCESS` marker. |
| Manifest | Include file list, row counts, checksums, schema version, extract timestamp. |
| Batch identity | Provide `batch_id` or extract date/time. |
| Schema contract | Document columns, types, nullable rules, accepted values, encoding, delimiter, timezone. |
| Booking event identity | Provide stable `event_id` or `(booking_id, version_no)` and duplicate semantics. |
| Booking ordering | Provide `event_dttm`, `source_updated_at`, `sequence_no`, or equivalent. |
| Change semantics | Provide operation type or status transition semantics. |
| Delete semantics | Explain how removed cities/hotels are represented in full snapshots. |
| History support | For `partner_flg`, provide effective timestamp or reliable snapshots with retention. |
| Retention | Keep historical files long enough for rerun/backfill/audit. |
| SLA | Define when daily files are complete and ready. |
| Late data | Define how corrections for previous dates arrive. |

### 5.4 Entity-Specific Questions For TripMate

| Entity | Questions To Ask |
|---|---|
| City | Can cities disappear? Does key ever get reused? Which fields can change? |
| Hotel | Can hotel move to another city? Does `partner_flg` change within a day? Is there an effective timestamp? |
| Booking | What is the event key? What is booking key? How are duplicates defined? What orders changes? Are cancellations separate events? |
| Files | Are files complete when visible? Is there a manifest? Are old files retained? |
| Quality | What row counts/control totals can the source provide? |

### 5.5 Likely Grading Rubric For Task 2

| Component | Approx. Weight | What To Include |
|---|---:|---|
| Identify that changes are needed | 0.4 | Not “S3 is enough” |
| Immutable batches/manifest | 0.5 | No overwrite, `_SUCCESS`, checksum, counts |
| Booking event ordering/dedup | 0.4 | Event id/version/timestamps |
| Schema/data contract | 0.4 | Types, nullable, accepted values, schema version |
| History/retention/SLA | 0.3 | Retention, late data, effective dates |

### 5.6 Common Wrong Answers

| Wrong Answer | Why It Fails |
|---|---|
| “No changes needed, DWH can handle it” | Ignores unreproducible delivery and ambiguous duplicates |
| “Just add more columns” | Does not fix atomicity, manifest, overwrite, ordering |
| “Use latest file only” | No rerun, no audit, no historical replay |
| “DWH will deduplicate somehow” | Dedup requires event semantics from source |

## 6. Task 3 - Tools For ETL And Reporting

### 6.1 What The Task Explicitly Asks

For the solution in task 1, choose tools from the course for:

- loading data from source to DWH;
- ETL/ELT transformations inside DWH;
- reports, dashboards, analytical marts.

For each tool:

- what problem it solves;
- where it is used;
- how it is applied in the solution.

### 6.2 Tool Boundary Model

A strong answer separates responsibilities.

| Tool | Responsibility | Not Responsible For |
|---|---|---|
| Airflow | Orchestration, scheduling, dependencies, retries, monitoring | Complex SQL business logic itself |
| Python with S3/DB libraries | Ingestion from S3, file validation, RAW loading | Maintaining transformation lineage across SQL models |
| dbt | SQL transformations, dependency graph, tests, snapshots, docs | Fetching files from S3 or scheduling DAGs |
| PostgreSQL/relational DWH | Store RAW/STG/DDS/MART tables | Orchestration and BI UX |
| ClickHouse | Optional fast serving layer for large marts | Source-of-truth DDS if the design says relational DWH |
| DataLens/BI | Dashboards and visual reports | Core DWH transformation logic |

### 6.3 Recommended Answer Structure

| Stage | Tool | Application |
|---|---|---|
| S3 to RAW | Airflow + Python (`boto3`, DB connector) | Airflow DAG detects ready batch, Python reads S3, validates manifest/checksum, loads RAW |
| RAW/STG/DDS/MART transformations | dbt | `source()` RAW tables, `stg_*` models, DDS dimensions/facts, SCD snapshots or incremental models, tests |
| Orchestration of transformations | Airflow | Run `dbt build`, manage dependencies, retries, alerts, data intervals |
| Data quality | dbt tests + SQL/Python checks | Not-null, unique, relationships, accepted values, freshness/reconciliation |
| Reporting | DataLens over marts | Dashboards by city/date/status/partner count |
| Optional serving | ClickHouse | Publish aggregate marts if BI needs faster response |

### 6.4 Likely Grading Rubric For Task 3

| Component | Approx. Weight | What To Include |
|---|---:|---|
| Correct ingestion tool choice | 0.4 | Airflow + Python/S3 client, not dbt alone |
| Correct transformation tool choice | 0.5 | dbt for SQL graph, tests, snapshots/incremental |
| Correct reporting tool choice | 0.4 | DataLens/BI and marts |
| Application to task 1 | 0.5 | Explain exactly where each tool fits TripMate flow |
| Tool boundaries | 0.2 | Avoid role confusion |

### 6.5 Common Wrong Answers

| Wrong Answer | Why It Fails |
|---|---|
| “dbt loads files from S3” | dbt is not the ingestion/orchestration tool |
| “Airflow transforms all data” | Airflow should orchestrate, not hold business SQL logic |
| “BI tool creates all marts” | Business logic becomes hidden and inconsistent |
| “Use only cron scripts” | Weak for dependencies, retries, observability |

## 7. Task 4 - Adding A Second Source

### 7.1 What The Task Explicitly Says

A new source appears later. It provides the same business data:

- bookings;
- users;
- cities;
- hotels.

But it has:

- its own object identifiers;
- a different delivery/data format.

Analysts want unified reports from both sources.

The answer must explain:

- architecture changes;
- which layers/tables/load processes/user marts need changes;
- risks of integration.

### 7.2 What The Task Is Really Testing

This is a multi-source DWH integration task.

The correct answer should say that source-specific identifiers cannot become enterprise DWH identifiers. The DWH needs:

- `source_system_cd`;
- source-to-DWH mapping tables;
- retained/surrogate keys;
- conformed dimensions;
- canonical staging;
- MDM/survivorship rules;
- source-specific RAW/STG adapters;
- revised marts and DQ checks.

### 7.3 Layer Changes

| Layer | Required Changes |
|---|---|
| RAW | Add new source raw tables or generic raw ingestion with source code and file metadata |
| STG | Add source-specific staging to normalize format, types, statuses, timezones, currencies |
| Canonical STG | Optional but recommended layer where both sources match one canonical contract |
| DDS | Refactor dimensions/facts to use retained keys and `source_system_cd` lineage |
| Mapping | Add source-to-DWH mapping tables for city, hotel, user, booking |
| MART | Rebuild marts over unified DDS and add source filters/coverage indicators |
| DQ | Add cross-source duplicate checks, reconciliation, semantic mapping tests |
| Metadata | Add source contracts, source priorities, ownership, lineage docs |
| Orchestration | Add new source DAG/branch and coordinate readiness of unified marts |

### 7.4 Tables To Add Or Change

Recommended additions:

```text
dds.dim_source_system

dds.map_city_source_to_rk
dds.map_hotel_source_to_rk
dds.map_user_source_to_rk
dds.map_booking_source_to_rk

dds.dim_city_conformed
dds.dim_hotel_conformed
dds.dim_user_conformed
dds.fact_booking_event_conformed
dds.fact_booking_current_conformed

stg.<new_source>_city
stg.<new_source>_hotel
stg.<new_source>_user
stg.<new_source>_booking

stg.canonical_city
stg.canonical_hotel
stg.canonical_user
stg.canonical_booking
```

If task 1 solution already included `source_system_cd` and retained keys, task 4 is an extension. If task 1 used source IDs directly, task 4 becomes a refactoring.

### 7.5 Key Integration Problem

Example:

```text
TripMate hotel_id = 100
New source hotel_id = 100
```

These may be different hotels. Or the same hotel can have different IDs in different systems.

Correct DWH model:

```text
(source_system_cd, source_hotel_id) -> hotel_rk
```

The same applies to cities, users, and bookings.

### 7.6 Golden Record And MDM Rules

When sources disagree, the DWH needs rules.

| Conflict | Required Rule |
|---|---|
| Different city names | Standardization or trusted source priority |
| Different hotel attributes | Survivorship rule by field/source/freshness |
| Different booking statuses | Canonical status mapping |
| Different costs/currencies | Currency normalization and source priority |
| Different user identifiers | Identity resolution and privacy policy |
| Duplicate bookings across sources | Match/merge rule or explicit source-separated metrics |

### 7.7 User Mart Changes

Existing marts may need changes because:

- metrics may now include two sources;
- historical values can change after integration;
- source coverage may be incomplete;
- users may need filters by source;
- duplicates across sources can inflate counts;
- definitions of booking status/cost may differ.

Recommended mart additions:

| Mart Feature | Why |
|---|---|
| `source_system_cd` dimension/filter | Transparency |
| unified metrics | Combined reporting |
| source-specific metrics | Debugging and reconciliation |
| data coverage indicators | Trust and completeness |
| refreshed metric definitions | Avoid old one-source assumptions |

### 7.8 Risks

| Risk | Impact |
|---|---|
| ID collisions | Wrong joins and merged entities |
| Duplicate business entities | Inflated counts and revenue |
| Different semantics | Status/cost/user meaning may not match |
| Different granularity | One source may emit events, another snapshots |
| Different timezones | Daily reports shift |
| Different currencies | Incorrect revenue aggregation |
| Incomplete history | Backfill and trend breaks |
| Different SLA | Unified marts wait for slower source or show partial data |
| Poor matching quality | False merges or missed duplicates |
| PII/user privacy | User integration can create sensitive linked profiles |
| Recalculated history | Users see changed historical numbers |
| More complex DQ | More checks and ownership are needed |

### 7.9 Likely Grading Rubric For Task 4

| Component | Approx. Weight | What To Include |
|---|---:|---|
| Source-specific RAW/STG | 0.3 | Separate ingestion and normalization |
| `source_system_cd` and mapping | 0.5 | Core multi-source key design |
| Conformed DDS | 0.4 | Unified dimensions/facts |
| Marts and processes | 0.3 | Rebuild/reporting changes |
| Risks | 0.5 | ID, semantic, quality, SLA, privacy risks |

### 7.10 Common Wrong Answers

| Wrong Answer | Why It Fails |
|---|---|
| “Just append new source rows to existing tables” | ID collisions and semantic conflicts |
| “Use new source IDs as DWH IDs” | DWH keys become source-dependent |
| “Create separate marts only” | No unified reports |
| “Merge by name” | Unstable and unsafe identity resolution |
| “No user dimension changes needed” | New source explicitly includes users |

## 8. Task 5 - Operating The DWH And Restoring Trust

### 8.1 What The Task Explicitly Says

The project has been fully implemented. Users still distrust the data. Can this be fixed? Describe a solution.

### 8.2 Strong Position

Yes, but not by telling users that the data is correct. Trust is restored by transparent, repeatable evidence:

- quality checks;
- reconciliation;
- freshness and SLA monitoring;
- lineage;
- data catalog/glossary;
- certified marts;
- ownership;
- incident process.

### 8.3 Root Causes Of Distrust

| Root Cause | Symptom |
|---|---|
| No metric definitions | Different users count bookings differently |
| No lineage | Users cannot see where numbers come from |
| No freshness visibility | Users do not know whether data is current |
| Past incidents were not explained | Users remember failures |
| No reconciliation with source | Source and DWH totals diverge silently |
| No owner | Nobody is accountable for a bad metric |
| Too much BI-layer logic | Dashboards disagree with each other |
| No DQ dashboard | Users see numbers but not quality state |

### 8.4 Recommended Solution

| Measure | Purpose |
|---|---|
| Define business glossary | Align meanings of booking, cancellation, partner hotel, revenue |
| Add dbt tests/DQ checks | Catch nulls, duplicates, invalid statuses, broken relationships |
| Add reconciliation | Compare row counts and key metrics against source control totals |
| Add freshness checks | Show when data was last updated and whether SLA is met |
| Publish lineage | Let users trace mart -> DDS -> STG -> RAW -> S3 |
| Certify key marts | Mark approved datasets for reporting |
| Assign data owners/stewards | Make responsibility clear |
| Create incident process | Detect, notify, fix, write postmortem |
| Add DQ dashboard | Make quality status visible to users |
| Communicate limitations | Explain known gaps, delays, and source issues |

### 8.5 Likely Grading Rubric For Task 5

| Component | Approx. Weight | What To Include |
|---|---:|---|
| Yes, it can be fixed | 0.2 | Clear position |
| DQ/monitoring | 0.3 | Automated checks, freshness, reconciliation |
| Transparency | 0.2 | Lineage, docs, glossary, certified marts |
| Process/ownership | 0.2 | Owners, incidents, SLA |
| User communication | 0.1 | Explain and rebuild trust |

### 8.6 Common Wrong Answers

| Wrong Answer | Why It Fails |
|---|---|
| “Manually check data once” | Trust requires continuous evidence |
| “Tell users the data is correct” | No proof or transparency |
| “Make a prettier dashboard” | UX does not solve data correctness |
| “Add one test” | Too narrow: trust also needs lineage, SLA, owners, incidents |

## 9. Cross-Task Dependencies

The tasks build on each other.

| Earlier Choice | Later Effect |
|---|---|
| Include `source_system_cd` in task 1 | Makes task 4 easier |
| Use SCD2 for hotels in task 1 | Supports historical partner-count analysis |
| Add file registry/control tables in task 1 | Supports task 2 delivery contract and task 5 trust |
| Separate Airflow/Python/dbt in task 3 | Produces maintainable implementation model |
| Define DQ checks early | Supports task 5 user trust |
| Avoid source IDs as DWH keys | Supports task 4 multi-source integration |

## 10. Suggested Final Answer Structure

A clean final exam answer can be structured as follows.

### Task 1

1. State layered architecture.
2. List control tables.
3. List RAW tables and purpose.
4. List STG tables and purpose.
5. List DDS tables and purpose.
6. Explain SCD2 for hotel and partner count history.
7. Explain booking event dedup and current-state table.
8. Explain ETL methods by layer.
9. Mention DQ and idempotent rerun.

### Task 2

1. Say S3 is acceptable but delivery process must be formalized.
2. Require immutable batch prefixes.
3. Require manifest/checksum/row counts/schema version.
4. Require event IDs/order timestamps for booking.
5. Require retention, SLA, late data and delete semantics.

### Task 3

1. Airflow for orchestration.
2. Python/S3/DB connector for ingestion.
3. dbt for transformations, tests, snapshots, docs.
4. DataLens/BI for dashboards.
5. Optional ClickHouse for fast serving marts.

### Task 4

1. Add source-specific RAW/STG.
2. Add canonical STG.
3. Add `source_system_cd` and mapping tables.
4. Use retained keys and conformed dimensions.
5. Update facts and marts.
6. List integration risks.

### Task 5

1. Say yes, trust can be restored.
2. Add DQ checks, reconciliation, freshness.
3. Publish lineage and glossary.
4. Assign owners and incident process.
5. Certify marts and communicate status to users.

## 11. Agent Work Breakdown For Next Step

If the team prepares a final answer artifact, use this division.

| Agent | Work Package |
|---|---|
| Product/Exam Lead | Produce final answer outline and ensure all task prompts are answered |
| DWH Architect | Write task 1 and task 4 architecture sections |
| Data Quality/Governance Agent | Write task 2 and task 5 trust/DQ sections |
| dbt/SQL Engineer | Add concrete dbt/tool language for task 3 |
| Release/Packaging Agent | Format final answer and package it with repo if needed |

Recommended next artifact:

```text
docs/EXAM_FINAL_ANSWER_DRAFT.md
```

## 12. Final Takeaway

The exam rewards a DWH answer that preserves history, lineage, and trust. The best response does not over-focus on SQL DDL. It explains why each layer exists, how changes are loaded safely, how historical partner-count analytics remains correct, how tools are divided, how the design extends to multiple sources, and how users can trust the result.
