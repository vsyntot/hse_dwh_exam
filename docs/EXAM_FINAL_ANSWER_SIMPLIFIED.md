# Упрощённый Финальный Ответ На Экзаменационные Задачи

Источник: `Экзамен по курсу Базы данных и хранилища данных 2026.docx`.

Статус: `SIMPLIFIED_HANDOFF`.

Примечание: это компактная версия ответа, реалистичная для ручной подготовки примерно за 1 час. Расширенная версия с подробными пояснениями и встроенными PUML-блоками сохранена в `docs/EXAM_FINAL_ANSWER_DRAFT.md`. Схемы вынесены в `docs/diagrams/*.puml`.

## Задача 1. Хранилище Данных TripMate

Для TripMate я бы строил многослойную DWH-архитектуру на реляционной СУБД:

```text
S3 landing -> RAW/ODS -> STG -> DDS -> MART/BI
                    + control/DQ metadata
```

Схемы:

- `docs/diagrams/01_tripmate_dwh_layers.puml` - общий поток загрузки.
- `docs/diagrams/02_tripmate_dds_model.puml` - DDS-модель и метрики.

### Основные объекты

| Слой | Объекты | Назначение |
|---|---|---|
| Control | `etl.load_batch`, `etl.file_registry`, `etl.dq_issue` | Batch/file metadata, статусы загрузки, row counts, checksum, ошибки DQ и rerun. |
| RAW/ODS | `raw.tripmate_city_raw`, `raw.tripmate_hotel_raw`, `raw.tripmate_booking_raw` | Append-only хранение исходных строк из S3 с `batch_id`, `source_file_path`, `loaded_dttm`. |
| STG | `stg.tripmate_city_snapshot`, `stg.tripmate_hotel_snapshot`, `stg.tripmate_booking_change` | Типизация, нормализация, базовые проверки, дедупликация booking events. |
| DDS | `dds.dim_city`, `dds.dim_hotel_scd2`, `dds.fact_booking_event`, `dds.fact_booking_current`, `dds.fact_city_partner_hotels_daily` | Основная пользовательская модель: измерения, история hotel, факты booking, snapshot partner hotel count. |
| MART | `mart.dm_booking_partner_hotels_city_daily` | BI-витрина по датам, городам, partner hotel count, статусам и стоимости бронирований. |

### Важные особенности структуры

- Везде нужны `batch_id`, `source_system_cd`, source keys, DWH surrogate/retained keys, `processed_dttm`, `source_file_path`.
- `city` можно грузить как Type 1 dimension; если город исчез из full snapshot, его лучше деактивировать через `active_flg/deleted_flg`, а не физически удалять.
- `hotel` нужен как SCD2, потому что `partner_flg` меняется во времени.
- `booking` нужно моделировать как event fact: одна строка `dds.fact_booking_event` = одно дедуплицированное изменение booking.
- Для удобства можно иметь `dds.fact_booking_current`: одна строка на booking с последним состоянием.
- Для анализа partner hotels нужен `dds.fact_city_partner_hotels_daily`: `report_dt`, `city_rk`, `partner_hotel_cnt`.

### История `partner_flg`

`partner_flg` нельзя хранить только как current value. Иначе отель, который стал партнёром сегодня, будет ошибочно считаться партнёром в прошлых периодах.

В `dds.dim_hotel_scd2` нужны поля:

```text
hotel_rk, source_hotel_id, city_rk, partner_flg,
valid_from_dttm, valid_to_dttm, current_flg, attr_hash
```

`valid_from_dttm` лучше брать из business date snapshot / extract timestamp, а не из технического `processed_dttm`. Если TripMate не передаёт точное время изменения `partner_flg`, история корректна на уровне даты/момента выгрузки.

Partner hotel count считается as-of:

```sql
where report_dt >= valid_from_dttm::date
  and report_dt <  valid_to_dttm::date
  and partner_flg = true
```

Для основного сценария бронирования соединяются с partner-count по `destination_city_rk` и выбранной дате анализа: `event_dttm`, `booking_created_dt` или `trip_start_dt` по определению метрики.

### Booking events и дубли

В `dds.fact_booking_event` нужны, например:

```text
booking_event_rk, source_booking_event_id, source_booking_id,
source_user_id/user_rk, hotel_rk, destination_city_rk,
trip_start_dt, trip_end_dt, booking_status,
booking_amount, booking_currency, event_dttm,
event_version/event_sequence, batch_id
```

Дедупликация не должна быть `select distinct`. Нужна детерминированная логика:

1. Группируем по `(source_system_cd, source_booking_event_id)`.
2. Выбираем canonical row через `row_number()` по `event_version/event_sequence`, `source_updated_dttm`, `extract_dttm`, `source_file_path`.
3. Конфликтующий payload по одному event key пишем в `etl.dq_issue`.
4. В DDS ставим unique constraint на `(source_system_cd, source_booking_event_id)`.

Важно не завысить метрики. `booking_count` считаем по `fact_booking_current`, по creation/confirmation event или как `count(distinct booking_rk)`. `booking_event_count` считаем отдельно по строкам event fact.

### ETL-процедуры

| Переход | Метод |
|---|---|
| S3 -> RAW | Append-only insert. До исправления процесса фиксируем object metadata; после согласования требуем manifest/checksum/row count. |
| RAW -> STG city/hotel | Delete+insert per batch или temp table swap, типизация и DQ. |
| RAW -> STG booking | Детерминированная дедупликация + quarantine/DQ для плохих строк. |
| STG -> DDS city | Upsert Type 1 или SCD2 при необходимости. |
| STG -> DDS hotel | SCD2 merge по `attr_hash`. |
| STG -> DDS booking event | Insert only new deduplicated events. |
| DDS event -> DDS current | Upsert latest booking state. |
| DDS -> partner count / MART | Incremental или delete+insert affected dates/reporting window. |

## Задача 2. Встреча С Командой TripMate

S3 как транспорт подходит. Менять нужно процесс поставки данных.

Что надо исправить:

| Требование | Зачем |
|---|---|
| Immutable batch prefixes | Чтобы старый путь не начинал содержать другие данные после перезаписи. |
| `_SUCCESS` или `manifest.json` | Чтобы DWH не читал неполную поставку. |
| Checksum, file size, row count | Для контроля полноты и повторяемости загрузки. |
| Schema version / data contract | Чтобы изменения схемы не ломали STG/DDS незаметно. |
| Extract timestamp / batch id | Для lineage и корректного SCD2. |
| Booking event id, version/sequence, event/update timestamp | Для порядка событий и дедупликации. |
| Semantics for missing rows in full snapshots | Чтобы понимать, исчезновение city/hotel означает delete, inactive или ошибку выгрузки. |
| Retention, backfill, late data policy, SLA | Для восстановления, исправлений и контроля свежести. |

Пока TripMate перезаписывает current snapshot, DWH может защищаться immutable RAW copy каждого прочитанного состояния. Но целевой процесс всё равно должен быть batch-based и контрактным.

## Задача 3. Выбор Инструментов

| Этап | Инструмент | Как использовать |
|---|---|---|
| Source -> RAW | Airflow + Python/boto3/DB connector | Airflow запускает DAG, Python читает S3, проверяет manifest/checksum и пишет RAW/control tables. |
| Transformations inside DWH | dbt | STG/DDS/MART SQL-модели, SCD2/snapshots, incremental models, tests, docs, lineage. |
| Orchestration | Airflow | Schedule, dependencies, retries, backfill, SLA, alerts. |
| Data quality | dbt tests + custom SQL checks | not null, unique, relationships, accepted values, freshness, reconciliation. |
| Reporting | DataLens/BI | Дашборды и отчёты поверх MART или сертифицированного DDS. |

Разделение ответственности: dbt не читает S3 как ingestion tool, Airflow не должен содержать бизнес-SQL, BI не должен быть единственным местом определения метрик.

## Задача 4. Добавление Нового Источника

Если появляется второй источник с теми же бизнес-данными, но своими ID и форматом, нельзя просто добавить его строки в текущие таблицы по source id. Нужна multi-source архитектура.

Схема: `docs/diagrams/03_multisource_extension.puml`.

Что меняется:

| Слой | Изменения |
|---|---|
| S3/landing | Отдельные префиксы, manifest и data contract для нового источника. |
| RAW/STG | Source-specific таблицы: `raw.source2_*`, `stg.source2_*`. |
| Canonical STG | Приведение city/hotel/user/booking к общей модели: статусы, даты, currency, timezone. |
| MDM/xref | `mdm.source_city_xref`, `mdm.source_hotel_xref`, `mdm.source_user_xref`, `mdm.source_booking_xref`. |
| DDS | Conformed dimensions/facts: `dds.dim_city`, `dds.dim_hotel_scd2`, `dds.dim_user`, `dds.fact_booking_event`. |
| MART | Единые витрины по обоим источникам + разрез `source_system_cd` для контроля. |

Нужны ключи:

```text
source_system_cd + source_id -> DWH retained/surrogate key
```

Например, `(source_system_cd, source_hotel_id) -> hotel_rk`.

Риски интеграции:

- одинаковые source id могут означать разные объекты;
- один и тот же hotel/user может прийти из двух источников под разными id;
- статусы, даты, currency, timezone и cancellation semantics могут отличаться;
- плохой golden record испортит DDS;
- user data требует минимизации PII, masking/hashing identifiers и access control;
- единые витрины могут дать двойной счёт без cross-source deduplication.

## Задача 5. Эксплуатация И Доверие

Да, ситуацию можно исправить. Доверие появляется не от ручной проверки, а от постоянной системы доказуемого качества данных.

Схема: `docs/diagrams/04_dq_trust_operations.puml`.

Что нужно сделать:

| Мера | Содержание |
|---|---|
| Automated DQ checks | not null, unique, FK, accepted values, SCD2 overlaps, duplicate booking events. |
| Reconciliation | Сверка source/manifest totals с RAW, STG, DDS, MART. |
| Freshness/SLA | Last successful load, delay, SLA status, alerts. |
| Lineage | От BI-метрики до MART/DDS/STG/RAW/source file. |
| DQ dashboard | Видимые пользователям свежесть, ошибки, known issues, статус загрузок. |
| Glossary | Определения метрик: booking, partner hotel, active hotel, revenue, cancellation. |
| Ownership | Business owner, data steward, engineering owner. |
| Incident process | Impact assessment, fix, backfill, postmortem, коммуникация пользователям. |
| Certified marts | Разделить официальные витрины и экспериментальные таблицы. |

Итог: пользователи начинают доверять данным, когда видят свежесть, качество, lineage, определения метрик, владельцев и процесс исправления инцидентов.
