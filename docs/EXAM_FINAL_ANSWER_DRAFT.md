# Финальный Ответ На Экзаменационные Задачи

Источник: `Экзамен по курсу Базы данных и хранилища данных 2026.docx`.

Статус: `READY_FOR_HANDOFF`.

Покрытие требований отслеживается в `docs/EXAM_SCORING_CHECKLIST.md`; прогресс реализации - в `docs/EXAM_PROGRESS.md`.

## Вводная Рамка Ответа

Для TripMate нужна слоистая, воспроизводимая и исторически корректная DWH-архитектура: `S3 -> RAW/ODS -> STG -> DDS -> MART/BI`. RAW сохраняет исходные данные и технический lineage, STG отвечает за нормализацию, контроль качества и дедупликацию, DDS хранит устойчивые измерения/факты и историю изменений, MART/BI предоставляет подготовленные витрины для отчётности. Ключевые риски решения: нельзя потерять историю `partner_flg`, нельзя считать дубли booking events как реальные события, загрузки должны быть идемпотентными, а пользователи должны видеть качество, происхождение и свежесть данных.

## Задача 1. Хранилище Данных TripMate

Я бы проектировал хранилище не как три таблицы, повторяющие источник, а как многослойную DWH-модель. Источник может присылать текущие слепки `city` и `hotel`, а также поток изменений `booking`, но в DWH эти сущности должны храниться с технической трассировкой, дедупликацией, историей и удобными слоями для аналитики.

### 1.1 Общая Архитектура

Предлагаемая схема:

```text
TripMate export -> S3 landing -> RAW/ODS -> STG -> DDS -> MART/BI
                         |
                         v
                  control/DQ metadata
```

PUML-схема общей архитектуры сохранена в `docs/diagrams/01_tripmate_dwh_layers.puml`:

```plantuml
@startuml 01_tripmate_dwh_layers
skinparam componentStyle rectangle
skinparam shadowing false
skinparam defaultFontName Arial
title TripMate DWH: слоистая загрузка и роли инструментов

actor "TripMate" as tripmate
cloud "S3 landing\nas-is: current snapshot files\ntarget: immutable batch + manifest" as s3
component "Airflow\norchestration, retries, SLA" as airflow
component "Python/boto3/DB connector\nS3 -> RAW ingestion" as python
component "dbt\nSQL models, tests, docs" as dbt
actor "DDS users" as dds_users
actor "BI users" as bi_users

rectangle "Relational DWH" as dwh {
  database "etl.load_batch\netl.file_registry\netl.dq_issue" as ctl
  database "RAW/ODS\nappend-only source rows\nfile/batch lineage" as raw
  database "STG\ntyped rows, validation, dedup" as stg
  database "DDS\ndimensions, SCD2, facts\nuser-queryable" as dds
  database "MART\ncertified analytical marts" as mart
}

tripmate --> s3 : daily files
s3 --> airflow : sensor / readiness check
airflow --> python : run ingestion task
python --> raw : append immutable RAW batch
python --> ctl : register batch/file metadata
raw --> stg : dbt normalization, validation, dedup
stg --> dds : dbt SCD2 + facts
stg --> ctl : DQ issues
raw --> ctl : row counts, checksums
dbt --> stg : build STG models
dbt --> dds : build DDS models
dbt --> mart : build MART models
ctl ..> airflow : statuses, alerts, rerun decisions
mart --> bi_users : dashboards / reports
dds --> dds_users : direct DDS access

note right of s3
As-is: TripMate может перезаписывать current S3 path.
Target после встречи: immutable batch prefixes,
manifest, checksum, row count, schema version.
end note

note right of raw
DWH сохраняет каждое прочитанное состояние
как immutable RAW batch даже до исправления S3-процесса.
end note

@enduml
```

Назначение слоёв:

| Слой | Роль |
|---|---|
| S3 landing | Внешняя зона поставки файлов от TripMate. Если источник пока перезаписывает current snapshot в S3, ingestion фиксирует прочитанный batch через checksum/metadata и сохраняет immutable copy в RAW; целевой процесс после встречи - неперезаписываемые batch prefixes. |
| Control/metadata | Управление batch, файлами, статусами загрузки, row counts, ошибками качества и rerun. |
| RAW/ODS | Append-only хранение исходных строк почти без бизнес-преобразований. Нужен для аудита, восстановления и разбора инцидентов. |
| STG | Приведение типов, нормализация названий полей, дедупликация, базовые DQ-проверки, карантин плохих строк. |
| DDS | Основная реляционная модель: conformed dimensions, SCD2-история, факты booking events и текущие состояния. Пользователи могут работать с DDS напрямую. |
| MART/BI | Витрины под конкретные отчёты: агрегаты по городам, партнёрским отелям, бронированиям, статусам, периодам. |

### 1.2 Объекты БД И Назначение

| Слой | Объект | Назначение |
|---|---|---|
| Control | `etl.load_batch` | Одна запись на batch/запуск: источник, дата данных, статус, время старта/окончания, количество файлов, количество строк, результат проверок. |
| Control | `etl.file_registry` | Реестр S3-файлов: путь, размер, checksum, schema version, дата извлечения, row count, статус обработки. Используется для идемпотентности и защиты от повторной загрузки. |
| Control | `etl.dq_issue` | Ошибки качества: нарушенные ключи, невалидные даты, конфликтующие дубли, расхождения row count, нарушенные FK. |
| RAW | `raw.tripmate_city_raw` | Все строки текущего snapshot `tripmate_city` в исходном виде с `batch_id`, `source_file_path`, `loaded_dttm`. |
| RAW | `raw.tripmate_hotel_raw` | Все строки текущего snapshot `tripmate_hotel` в исходном виде. Хотя источник хранит только current state, RAW сохраняет каждый полученный snapshot. |
| RAW | `raw.tripmate_booking_raw` | Все строки событий изменения booking, включая возможные дубли по event key. На RAW-слое дубли не удаляются. |
| STG | `stg.tripmate_city_snapshot` | Очищенный snapshot городов: приведённые типы, проверка уникальности source city key, нормализованные атрибуты. |
| STG | `stg.tripmate_hotel_snapshot` | Очищенный snapshot отелей: проверка уникальности source hotel key, FK на city, подготовка `attr_hash` для поиска изменений. |
| STG | `stg.tripmate_booking_change` | Дедуплицированные и валидированные booking changes. Одна строка на canonical source event key; конфликтующие дубли уходят в DQ. |
| DDS | `dds.dim_city` | Измерение городов. Минимально Type 1 upsert по source city key; при необходимости можно добавить историю существования/атрибутов и `active_flg`/`deleted_flg`. |
| DDS | `dds.dim_hotel_scd2` | Историческое измерение отелей. Хранит версии hotel attributes, включая `partner_flg`, с периодами действия. |
| DDS | `dds.fact_booking_event` | Факт событий бронирования. Зерно: одно дедуплицированное изменение одного booking из TripMate, включая направление, даты поездки, пользователя, статус и стоимость. |
| DDS | `dds.fact_booking_current` | Опциональный convenience-факт/снимок текущего состояния booking для пользователей, которым нужен latest status без самостоятельной сборки событий. |
| DDS | `dds.fact_city_partner_hotels_daily` | Ежедневный snapshot количества партнёрских отелей по городам, рассчитанный из SCD2-истории hotel. |
| MART | `mart.dm_booking_partner_hotels_city_daily` | Витрина для BI: бронирования по датам, городам назначения, количеству партнёрских отелей, статусам и стоимости. |

PUML-схема DDS-модели и метрик сохранена в `docs/diagrams/02_tripmate_dds_model.puml`:

```plantuml
@startuml 02_tripmate_dds_model
skinparam shadowing false
skinparam defaultFontName Arial
hide circle
title TripMate DDS: историчность, booking facts и метрики partner hotels

entity "dds.dim_city" as dim_city {
  * city_rk
  --
  source_system_cd
  source_city_id
  city attributes
  active_flg / deleted_flg
}

entity "dds.dim_hotel_scd2" as dim_hotel {
  * hotel_version_rk
  --
  hotel_rk
  source_system_cd
  source_hotel_id
  city_rk
  partner_flg
  valid_from_dttm
  valid_to_dttm
  current_flg
  attr_hash
}

entity "dds.fact_booking_event" as fact_event {
  * booking_event_rk
  --
  source_booking_event_id
  booking_rk
  source_user_id / user_rk
  hotel_rk
  destination_city_rk
  trip_start_dt
  trip_end_dt
  booking_status
  booking_amount
  booking_currency
  event_dttm
  event_version / event_sequence
}

entity "dds.fact_booking_current" as fact_current {
  * booking_rk
  --
  latest_booking_event_rk
  current_booking_status
  current_amount
  current_hotel_rk
  current_destination_city_rk
}

entity "dds.fact_city_partner_hotels_daily" as partner_daily {
  * report_dt
  * city_rk
  --
  partner_hotel_cnt
}

entity "mart.dm_booking_partner_hotels_city_daily" as mart_daily {
  * report_dt
  * city_rk
  * partner_hotel_cnt_bucket
  --
  booking_count
  booking_event_count
  booking_amount
}

dim_city ||--o{ dim_hotel : city_rk

dim_city ||--o{ fact_event : destination_city_rk

dim_hotel ..> fact_event : as-of join by hotel_rk + analysis_dt

fact_event ||--o| fact_current : latest event per booking

dim_city ||--o{ partner_daily : city/date partner count

fact_current ..> mart_daily : aggregates booking_count
fact_event ..> mart_daily : aggregates booking_event_count / selected events
partner_daily ..> mart_daily : join by city_rk + report_dt

note right of dim_hotel
SCD2-версия hotel выбирается по условию:
analysis_dt >= valid_from_dttm
and analysis_dt < valid_to_dttm.
analysis_dt = event_dttm, booking_created_dt
или trip_start_dt по определению метрики.
end note

note bottom of mart_daily
booking_count нельзя считать как все строки event fact.
Использовать fact_booking_current, creation/confirmation event
или count(distinct booking_rk). booking_event_count считается отдельно.
end note

@enduml
```

### 1.3 Важные Особенности Структуры

Во всех слоях нужны технические поля:

| Поле/механизм | Зачем нужно |
|---|---|
| `batch_id` | Связь строки с конкретной поставкой и возможностью rerun. |
| `source_system_cd` | Код источника, например `TRIPMATE`. Важен уже сейчас, потому что позже может появиться второй источник. |
| Source business keys | Исходные ключи TripMate: `city_id`, `hotel_id`, `booking_id`, `booking_event_id`, `user_id` если он есть в booking payload. |
| Surrogate/retained keys | Внутренние ключи DWH: `city_rk`, `hotel_rk`, `booking_rk`, `booking_event_rk`, при наличии пользовательских атрибутов - `user_rk`. Они отделяют DWH от source id. |
| `processed_dttm` / `loaded_dttm` | Время обработки строки в DWH. |
| `source_file_path`, `source_file_checksum` | Lineage до конкретного файла. |
| `attr_hash` | Хэш бизнес-атрибутов для определения, изменилась ли версия city/hotel. |
| Unique constraints | Защита от дублей: например unique на `(source_system_cd, source_booking_event_id)` в `fact_booking_event`. |
| Fact grain | Явно фиксирует, что считается одной строкой факта. Это критично для booking events. |

Для `hotel` дополнительно нужны SCD2-поля:

| Поле | Смысл |
|---|---|
| `valid_from_dttm` | С какого момента версия hotel считается действующей. |
| `valid_to_dttm` | До какого момента версия действовала. Для текущей версии можно использовать техническую бесконечность. |
| `current_flg` | Признак текущей версии. |
| `deleted_flg` или `active_flg` | Что делать, если hotel исчез из полного snapshot. Это должно быть явно определено в контракте. |

Для `booking` важно не смешивать историю событий и текущее состояние. `fact_booking_event` хранит каждое изменение как событие, а `fact_booking_current` является производной таблицей с последним состоянием booking.

### 1.4 История `partner_flg` И Количество Партнёрских Отелей

`tripmate_hotel` приходит как полный текущий snapshot, но `partner_flg` меняется во времени. Если хранить hotel только как Type 1 и перезаписывать `partner_flg`, исторические отчёты будут неверными: отель, который стал партнёром сегодня, будет ошибочно считаться партнёром и в прошлых периодах.

Поэтому `dds.dim_hotel_scd2` должен хранить версии:

```text
hotel_rk, source_system_cd, source_hotel_id, city_rk,
hotel attributes, partner_flg,
valid_from_dttm, valid_to_dttm, current_flg, attr_hash
```

Логика загрузки:

1. В каждом новом hotel snapshot считается `attr_hash` по бизнес-атрибутам, включая `partner_flg`.
2. Если hotel новый, открывается первая версия.
3. Если hotel уже есть и `attr_hash` не изменился, новая версия не создаётся.
4. Если `attr_hash` изменился, старая текущая версия закрывается через `valid_to_dttm`, новая версия открывается с новым `valid_from_dttm`.
5. Если hotel пропал из полного snapshot, нужно либо закрывать его как неактивный, либо фиксировать это как отдельную бизнес-семантику после согласования с источником.

Для `valid_from_dttm` нужно использовать не технический `processed_dttm`, а бизнес-дату snapshot из manifest/extract timestamp. Если TripMate передаёт точное время изменения hotel, лучше использовать его; если нет, версия считается действующей с даты извлечения batch. `processed_dttm` остаётся только техническим временем обработки в DWH.

Важно ограничение: если TripMate передаёт только ежедневный полный snapshot hotel без точного timestamp изменения `partner_flg`, то история `partner_flg` корректна на уровне даты/момента выгрузки. Более точная event-time история возможна только если источник начнёт передавать время изменения атрибута.

Количество партнёрских отелей считается не по текущему `partner_flg`, а as-of на дату анализа:

```sql
where report_dt >= valid_from_dttm::date
  and report_dt <  valid_to_dttm::date
  and partner_flg = true
```

Допущение для ответа: для метрики "количество партнёрских отелей в городе" используется календарная `report_dt`. Если метрика строится относительно бронирований, то hotel version выбирается as-of по дате события booking или по дате создания booking, в зависимости от определения показателя.

Для основного сценария из задания витрина соединяет бронирования с количеством партнёрских отелей так: `fact_booking_event.destination_city_rk = fact_city_partner_hotels_daily.city_rk`, а дата соединения - заранее выбранная дата анализа. Явное допущение: для анализа спроса в момент бронирования берём `event_dttm`/`booking_created_dt`; для анализа поездок как фактического периода можно использовать `trip_start_dt`. Это определение должно быть зафиксировано в глоссарии метрик.

### 1.5 Booking Events И Дедупликация

`tripmate_booking` описывает изменения бронирований, а не только текущее состояние. Поэтому основная модель - event fact.

Зерно `dds.fact_booking_event`: одна строка = одно дедуплицированное изменение одного booking из TripMate.

Типовые поля:

```text
booking_event_rk,
source_system_cd,
source_booking_event_id,
source_booking_id,
source_user_id,
booking_rk,
user_rk или source_user_id как degenerate dimension,
hotel_rk,
destination_city_rk,
trip_start_dt,
trip_end_dt,
event_type,
booking_status,
event_dttm,
source_updated_dttm,
event_version или event_sequence,
booking_amount,
booking_currency,
batch_id,
processed_dttm
```

Дедупликация не должна быть простым `select distinct`, потому что одинаковый event key может прийти несколько раз, а payload может отличаться из-за повторной выгрузки или ошибки. Нужна детерминированная логика:

1. Партиционировать строки по `source_system_cd`, `source_booking_event_id`.
2. Выбрать canonical row через `row_number()` с устойчивым порядком: `event_version`/`event_sequence`, `source_updated_dttm`, `extract_dttm`, `source_file_path`.
3. Если один event key имеет конфликтующие бизнес-атрибуты, не молча выбирать случайную строку, а писать инцидент в `etl.dq_issue`.
4. В `dds.fact_booking_event` ставить unique constraint на `(source_system_cd, source_booking_event_id)`.
5. При rerun batch вставка должна быть идемпотентной: уже загруженный event key не создаёт новую строку факта.

`dds.fact_booking_current` можно строить как производную таблицу: одна строка на booking с последним состоянием по `event_dttm`, `event_version` или `event_sequence`. Это упрощает отчёты, но не заменяет event history.

Для отчётов важно не смешивать количество событий и количество бронирований. Если метрика называется `booking_count`, её нужно считать по `fact_booking_current`, по первому/создающему событию booking или как `count(distinct booking_rk)` из event fact. Если метрика называется `booking_event_count`, тогда считаются строки `fact_booking_event`.

### 1.6 ETL-Процедуры И Методы Загрузки

| Переход | Процедура | Метод |
|---|---|---|
| S3 -> RAW | До изменения процесса поставки: зафиксировать S3 object metadata, путь, размер, время чтения и доступный checksum/etag; DWH сохраняет каждое прочитанное current-состояние как отдельный immutable RAW batch. После согласования с TripMate: manifest, checksum и row count становятся обязательными условиями приёмки batch. | Append-only insert. RAW не перезаписывается. |
| RAW -> STG city | Привести типы, проверить уникальность city key внутри snapshot, отфильтровать/зафиксировать невалидные строки. | Delete+insert per batch или temp table swap. |
| RAW -> STG hotel | Привести типы, проверить уникальность hotel key, проверить FK на city snapshot, посчитать `attr_hash`. | Delete+insert per batch или temp table swap. |
| RAW -> STG booking | Привести типы, проверить обязательные ключи и даты, дедуплицировать по event key, конфликтующие дубли отправить в DQ. | Dedup with deterministic `row_number()` + quarantine invalid rows. |
| STG -> DDS city | Создать/обновить city dimension по source city key; если city исчез из полного snapshot, не удалять его физически из DDS, а деактивировать через `active_flg`/`deleted_flg` или закрыть историческую версию, чтобы не сломать ссылки исторических booking facts. | Upsert Type 1; SCD2 только если историчность city-атрибутов нужна бизнесу. |
| STG -> DDS hotel | Сравнить `attr_hash` с текущей версией hotel, закрыть старую версию и открыть новую при изменениях. | SCD2 merge. |
| STG -> DDS booking event | Вставить только новые дедуплицированные события, связать с `hotel_rk` и `destination_city_rk`; сохранить пользователя, даты поездки, статус и стоимость. | Insert new events with unique event key. |
| DDS event -> DDS current | Найти последнее событие по booking и обновить текущий snapshot. | Upsert latest state. |
| DDS -> partner count snapshot | Пересчитать даты/города, затронутые изменениями hotel SCD2. | Incremental или delete+insert affected dates. |
| DDS -> MART | Соединить booking current/выбранные booking events с daily partner-count по `destination_city_rk` и выбранной дате анализа; отдельно определить `booking_count` и `booking_event_count`, чтобы не завысить бронирования из-за нескольких изменений одного booking. Собрать агрегаты по датам, городам, количеству партнёрских отелей, статусам booking и стоимости. | Incremental или delete+insert reporting window. |

### 1.7 Контроль Качества И Идемпотентность

Идемпотентность должна строиться на `batch_id`, `file_registry`, unique constraints и явных правилах rerun:

| Область | Проверки/механизм |
|---|---|
| Файлы | Один и тот же S3 object с тем же checksum не загружается повторно как новый batch. Изменение checksum для уже опубликованного пути считается инцидентом. |
| City snapshot | Уникальность `source_city_id`, обязательные поля, допустимые значения country/region, row count reconciliation с manifest после внедрения контракта, контроль исчезнувших city без физического удаления из DDS. |
| Hotel snapshot | Уникальность `source_hotel_id`, наличие city, корректность `partner_flg`, обработка исчезнувших hotel. |
| Booking changes | Наличие `source_booking_event_id`, `source_booking_id`, `source_user_id`, `destination_city_id` или hotel/city link, `trip_start_dt`, `trip_end_dt`, `booking_status`, `amount`, `currency`, `event_dttm`; детерминированная дедупликация, контроль конфликтующих дублей. |
| Referential integrity | Booking event должен ссылаться на известный hotel/city или попадать в исключения до исправления. |
| Rerun | Повторный запуск того же batch не меняет итоговые DDS/MART-данные, кроме исправления ранее ошибочного batch по контролируемой процедуре. |

Такой дизайн позволяет отвечать на исторические вопросы, например сколько партнёрских отелей было в городе на конкретную дату, и одновременно защищает аналитику от дублей booking events и потери lineage.

## Задача 2. Встреча С Командой TripMate

S3 как транспорт и landing-zone подходит. Менять нужно не сам факт передачи через S3, а процесс поставки: сейчас он должен стать контрактным, атомарным, воспроизводимым и пригодным для аудита. Если TripMate пока перезаписывает current snapshot в одном и том же S3-пути, DWH может временно защититься immutable RAW-копией каждого прочитанного batch и фиксацией object metadata. Но это не снимает риск неоднозначной поставки; целевое требование к источнику - явные batch с обязательным manifest/checksum/row count.

Что нужно зафиксировать с командой TripMate:

| Изменение | Что именно требовать | Какой риск закрывает |
|---|---|---|
| Immutable batch prefixes | Публиковать данные в неперезаписываемые пути вида `entity=hotel/load_dt=YYYY-MM-DD/batch_id=.../`. Исправления отдавать новым batch, а не перезаписью старого пути. | Защита от ситуации, когда повторный запуск DWH читает уже другой файл по тому же пути. |
| Readiness marker или manifest | Считать batch готовым только после появления `_SUCCESS` или `manifest.json`. Manifest должен содержать список файлов, checksum, row count, schema version, extract timestamp, тип поставки. | Защита от чтения неполной выгрузки и от незаметной потери файлов. |
| Data contract | Для `city`, `hotel`, `booking` зафиксировать схему, типы, nullable/non-nullable поля, ключи, timezone, допустимые значения и правила изменения схемы. | Предсказуемость STG/DDS-преобразований и управляемые изменения. |
| Full snapshot semantics | Для `city` и `hotel` явно определить, что означает отсутствие записи в полном snapshot: удаление, деактивация, временная ошибка или фильтрация. | Корректная обработка исчезнувших городов/отелей и SCD2-истории. |
| Booking event semantics | Для `booking` обязательны стабильный `booking_event_id`, `booking_id`, `source_user_id`, направление/город или hotel reference, `trip_start_dt`, `trip_end_dt`, `booking_status`, стоимость/валюта, `event_dttm`, `source_updated_dttm`, `event_version` или `event_sequence`. | Детерминированная дедупликация, правильный порядок изменений booking и сохранение всех бизнес-атрибутов из постановки. |
| Duplicate policy | TripMate должен подтвердить, что повтор одного `booking_event_id` означает технический дубль, а не новое бизнес-событие. Конфликтующий payload по одному event id должен считаться ошибкой. | Защита фактов от завышения количества событий и бронирований. |
| Reconciliation data | Передавать row counts по сущностям, количество уникальных ключей, период выгрузки, контрольные суммы. | Возможность сверить source -> RAW -> STG -> DDS. |
| SLA, late data, backfill | Зафиксировать время публикации batch, допустимые задержки, правила поздних booking events, процедуру переотправки исторических периодов. | Управляемая свежесть витрин и корректная обработка исправлений. |
| Retention | Хранить опубликованные batch в S3 достаточно долго для расследований и восстановления. | Возможность восстановить DWH и доказать lineage. |

Итоговая позиция для встречи: S3 остаётся нормальным способом передачи, если TripMate поставляет не "файлы как получится", а версионированные batch с manifest, контрактом схемы, контрольными суммами, понятной семантикой full snapshot и стабильными ключами/порядком для booking events. Без этого DWH можно загрузить технически, но нельзя гарантировать историческую корректность, идемпотентность и доверие к отчётам.

## Задача 3. Выбор Инструментов Для ETL И Отчётности

| Этап | Инструмент | Задача | Как применяется в решении |
|---|---|---|---|
| Source -> RAW | Airflow + Python/boto3/DB connector | Забрать manifest и файлы из S3, проверить checksum/row count, загрузить строки в RAW, зарегистрировать batch/file metadata. | Airflow запускает ingestion task, Python-код читает S3 и пишет в DWH. dbt здесь не является ingestion-инструментом. |
| Transformations inside DWH | dbt | Построить STG, DDS и аналитические MART SQL-модели, инкрементальные модели, SCD2/snapshot-логику, документацию и lineage. | dbt models описывают `stg.tripmate_*`, `dds.dim_*`, `dds.fact_*`, `mart.dm_*`. Для `hotel` можно использовать dbt snapshot или incremental merge с SCD2-логикой. Именно dbt/SQL создаёт аналитические витрины как таблицы/представления в DWH. |
| Orchestration | Airflow | Расписание, зависимости, retries, backfill, SLA, алерты, порядок запуска source -> RAW -> STG -> DDS -> MART. | DAG: sensor/manifest check -> load RAW -> dbt run/test -> publish marts -> notify. Airflow не должен содержать основную бизнес-SQL-логику. |
| Data quality | dbt tests + custom SQL checks | Проверки not null, unique, relationships, accepted values, row count reconciliation, freshness, duplicate booking events. | dbt tests ловят нарушения в STG/DDS/MART; результаты пишутся в `etl.dq_issue` или DQ-dashboard. |
| Reporting | DataLens/BI tool | Дашборды и отчёты для пользователей поверх готовых витрин. | BI подключается к MART и, при необходимости, к сертифицированным DDS-таблицам. Core DWH logic и определения метрик не должны жить только в формулах BI-отчёта. |

Разделение ответственности принципиально:

- Airflow управляет процессом, но не заменяет слой SQL-трансформаций.
- Python/boto3 решает ingestion из S3, но не должен становиться местом всей бизнес-логики DWH.
- dbt строит и тестирует модели внутри DWH, но не должен отвечать за атомарное чтение S3-поставок.
- BI показывает сертифицированные данные, но не должен исправлять ошибки моделирования или держать единственную версию бизнес-метрик.

## Задача 4. Добавление Нового Источника

Если появляется второй источник с теми же бизнес-сущностями, но со своими идентификаторами и форматом, архитектуру нужно не переписать, а расширить. Главный принцип: source id не должен становиться корпоративным DWH id. Иначе появятся коллизии, дубли одних и тех же отелей/пользователей и некорректные агрегаты.

Изменения по слоям:

| Слой | Что меняется |
|---|---|
| S3/landing | Для нового источника создаются отдельные префиксы, manifest и data contract. Формат может отличаться, но batch-процесс должен быть таким же управляемым. |
| RAW/ODS | Добавляются source-specific RAW-таблицы: например `raw.source2_city_raw`, `raw.source2_hotel_raw`, `raw.source2_booking_raw`, `raw.source2_user_raw`. Исходный формат сохраняется без попытки сразу привести всё к TripMate. |
| STG | Добавляются source-specific STG-таблицы и затем canonical STG или normalization layer: единые поля для city, hotel, user, booking event, status, dates, currency. |
| DDS | DDS остаётся conformed-слоем. В `dds.dim_city`, `dds.dim_hotel_scd2`, `dds.dim_user`, `dds.fact_booking_event` попадают уже сопоставленные бизнес-сущности с внутренними DWH-ключами. |
| MART | Витрины пересчитываются по conformed DDS. В них можно добавить разрез `source_system_cd`, но общие метрики должны считаться по DWH-ключам, а не по source id. |

PUML-схема расширения под второй источник сохранена в `docs/diagrams/03_multisource_extension.puml`:

```plantuml
@startuml 03_multisource_extension
skinparam componentStyle rectangle
skinparam shadowing false
skinparam defaultFontName Arial
title Подключение второго источника: source-specific ingestion -> conformed DDS

cloud "TripMate S3" as tm_s3
cloud "New source landing" as ns_s3

rectangle "Source-specific RAW/STG" as source_specific {
  database "raw.tripmate_*\nstg.tripmate_*" as tm_raw_stg
  database "raw.source2_*\nstg.source2_*" as ns_raw_stg
}

rectangle "Canonical / Normalization" as canonical {
  database "canonical_city" as c_city
  database "canonical_hotel" as c_hotel
  database "canonical_user" as c_user
  database "canonical_booking_event" as c_booking
}

rectangle "MDM / Identity Resolution" as mdm {
  database "mdm.source_city_xref" as x_city
  database "mdm.source_hotel_xref" as x_hotel
  database "mdm.source_user_xref" as x_user
  database "mdm.source_booking_xref" as x_booking
  database "mdm.match_rule\nmdm.golden_record_rule" as rules
}

rectangle "Conformed DDS" as dds {
  database "dds.dim_city" as d_city
  database "dds.dim_hotel_scd2" as d_hotel
  database "dds.dim_user" as d_user
  database "dds.fact_booking_event" as f_booking
}

database "MART\nunified reports across sources" as mart
actor "Analysts" as analysts

tm_s3 --> tm_raw_stg
ns_s3 --> ns_raw_stg

tm_raw_stg --> c_city
ns_raw_stg --> c_city

tm_raw_stg --> c_hotel
ns_raw_stg --> c_hotel

tm_raw_stg --> c_booking
ns_raw_stg --> c_booking
tm_raw_stg ..> c_user : user candidate from booking payload, if available
ns_raw_stg --> c_user

c_city --> x_city : source key -> city_rk
c_hotel --> x_hotel : source key -> hotel_rk
c_user --> x_user : source key -> user_rk
c_booking --> x_booking : source key -> booking_rk
rules ..> x_city
rules ..> x_hotel
rules ..> x_user
rules ..> x_booking

x_city --> d_city : resolved key
x_hotel --> d_hotel : resolved key
x_user --> d_user : resolved key
x_booking --> f_booking : resolved key
c_city --> d_city : canonical attributes
c_hotel --> d_hotel : canonical attributes + SCD2 changes
c_user --> d_user : canonical attributes / protected PII
c_booking --> f_booking : canonical booking events

d_city --> mart
d_hotel --> mart
d_user --> mart
f_booking --> mart
mart --> analysts

note right of mdm
Нельзя напрямую использовать идентификаторы источника
как корпоративные DWH-идентификаторы.
Нужны source_system_cd + source key + DWH retained key.
Неуверенные matches уходят в очередь review/exception.
end note

note bottom of c_user
Контроль user data: минимизация PII,
hash/mask external IDs, access control,
отдельные правила matching пользователей.
end note

@enduml
```

Нужные ключи и mapping-таблицы:

| Объект | Назначение |
|---|---|
| `source_system_cd` | Разделяет TripMate и новый источник во всех RAW/STG/DDS-таблицах. |
| `source_*_id` | Сохраняет исходный ключ конкретной системы. Например `(source_system_cd, source_hotel_id)`. |
| `*_rk` | Внутренний retained/surrogate key DWH: `city_rk`, `hotel_rk`, `user_rk`, `booking_rk`. |
| `mdm.source_city_xref` | Связь source city id с `city_rk`; правила сопоставления городов. |
| `mdm.source_hotel_xref` | Связь source hotel id с `hotel_rk`; нужна для объединения одного hotel из разных источников. |
| `mdm.source_user_xref` | Связь source user id с `user_rk`; особенно чувствительна к privacy и качеству match rules. |
| `mdm.source_booking_xref` | Связь source booking id с `booking_rk`, если одно бронирование может быть представлено в нескольких системах. |
| `mdm.match_rule` / `mdm.golden_record_rule` | Правила survivorship: какой источник приоритетнее для названия, адреса, координат, статуса, user attributes. |

Как меняются загрузки:

1. Для каждого источника ingestion остаётся отдельным до STG: разные форматы, схемы, SLA и DQ-проверки не нужно смешивать на RAW.
2. На canonical STG слой данные приводятся к единой бизнес-модели: статусы booking, даты, валюты, timezone, признаки партнёрства, адреса.
3. Перед DDS выполняется identity resolution: source keys сопоставляются с DWH retained keys через mapping/xref.
4. Если match не уверен, запись не должна автоматически склеиваться с существующей сущностью. Её лучше поместить в review/exception queue.
5. SCD2 для hotel сохраняется: если второй источник меняет атрибуты hotel, нужно определить survivorship rule и корректно открыть/закрыть версии.
6. Booking facts должны иметь единое зерно, но source event id остаётся частью lineage. Для предотвращения дублей нужен unique key уровня источника и, при необходимости, cross-source dedup key.

Как меняются витрины:

- В общих витринах показатели считаются по `city_rk`, `hotel_rk`, `user_rk`, `booking_rk`, а не по source id.
- Добавляется возможность фильтровать по `source_system_cd`, чтобы видеть вклад и качество каждого источника.
- Для метрик "всего отелей", "всего пользователей", "всего бронирований" нужны правила cross-source deduplication, иначе один и тот же бизнес-объект будет посчитан несколько раз.
- DQ-dashboard должен показывать качество отдельно по источникам и по итоговому conformed DDS.

Основные риски:

| Риск | Почему важен |
|---|---|
| Коллизии идентификаторов | `hotel_id = 123` в двух источниках может означать разные отели. |
| Дубли бизнес-сущностей | Один и тот же hotel/user может прийти из двух источников под разными id. |
| Разная семантика полей | `status`, `partner_flg`, даты, суммы и отмены могут означать не одно и то же. |
| Разные timezone/currency | Без нормализации будут неверные сравнения и суммы. |
| Неверный golden record | Плохие survivorship rules испортят DDS для всех пользователей. |
| Privacy по user data | Пользовательские данные требуют минимизации PII, хэширования/маскирования внешних identifiers, разграничения доступа, отдельного data contract и аккуратных правил matching. |
| Cross-source booking duplicates | Одно бронирование может быть создано в одной системе и обновлено в другой. |
| Разная свежесть источников | Общие витрины должны показывать freshness по каждому источнику, иначе пользователи будут сравнивать неполные данные. |

Итог: добавление источника требует source-specific RAW/STG, canonical normalization, mapping/xref, conformed DDS и явных MDM-правил. Простое добавление строк второго источника в существующие таблицы по его id приведёт к некорректной аналитике.

## Задача 5. Эксплуатация Хранилища И Доверие

Да, ситуацию можно исправить, но не просьбой "доверять команде", а созданием постоянной системы доказуемого качества данных. Пользователь должен видеть, откуда пришли данные, когда они обновились, какие проверки прошли и кто отвечает за исправление проблем.

PUML-схема операционного контура доверия сохранена в `docs/diagrams/04_dq_trust_operations.puml`:

```plantuml
@startuml 04_dq_trust_operations
skinparam componentStyle rectangle
skinparam shadowing false
skinparam defaultFontName Arial
title Контур доверия DWH: quality, lineage, SLA, incident process

actor "Users" as users
actor "Business owner" as business_owner
actor "Data steward" as steward
actor "Engineering owner" as eng_owner

component "Airflow DAGs\nschedule, SLA, retries, alerts" as airflow
component "dbt build / SQL pipeline\nDDS and MART build" as build
component "dbt tests + SQL checks\nnot null, unique, FK, accepted values, freshness" as dq_tests
database "etl.load_batch\netl.file_registry" as batch_meta
database "etl.dq_issue" as dq_issue
database "Certified MART/DDS datasets" as certified
component "DQ / Freshness dashboard" as dq_dashboard
component "Glossary + metric definitions" as glossary
component "Incident process\nimpact, fix, backfill, postmortem" as incident
component "Lineage\nBI metric -> MART -> DDS -> STG -> RAW -> source file" as lineage

airflow --> build : run pipeline
build --> batch_meta : load status, row counts, freshness
batch_meta --> dq_tests : reconciliation inputs
build --> dq_tests : models ready for checks
dq_tests --> dq_issue : failed checks
dq_tests --> certified : quality gate
build --> certified : publish after successful gates
certified --> users : trusted reports / DDS access
certified --> lineage
batch_meta --> lineage
lineage --> dq_dashboard
dq_issue --> dq_dashboard
batch_meta --> dq_dashboard
glossary --> users : metric meaning

dq_dashboard --> users : visible quality status
users --> incident : report suspicious data
dq_issue --> incident : known issues
incident --> steward : data quality ownership
incident --> eng_owner : pipeline fixes / rerun / backfill
incident --> business_owner : metric impact and acceptance
business_owner --> glossary : approve definitions
steward --> glossary : maintain definitions
eng_owner --> airflow : fix pipeline / rerun
incident --> dq_dashboard : status + postmortem

@enduml
```

Технические меры:

| Мера | Что сделать |
|---|---|
| Automated DQ checks | Проверки not null, unique, relationships/FK, accepted values, дубли booking events, пересечения SCD2-периодов, корректность `partner_flg`, валидность дат и валют. |
| Reconciliation | Сверять manifest row counts/checksums с RAW, затем RAW -> STG -> DDS -> MART. Для ключевых метрик сверять source totals и mart totals. |
| Freshness/SLA monitoring | Для каждой сущности показывать last successful load, задержку, SLA status, late/backfill events. Airflow должен алертить при нарушении. |
| Lineage | Хранить связь от BI-показателя до MART/DDS/STG/RAW, batch_id и source file. Это позволяет объяснить любое число в отчёте. |
| DQ issue storage | Все ошибки писать в `etl.dq_issue` с severity, owner, статусом и ссылкой на batch. |
| Certified marts | Отделить сертифицированные витрины от экспериментальных таблиц. Пользователи должны понимать, какие наборы данных являются официальными. |
| DQ dashboard | Дать пользователям страницу качества: свежесть, полнота, количество ошибок, известные инциденты, дата последней успешной загрузки. |

Процессные меры:

| Мера | Что сделать |
|---|---|
| Ownership | Назначить владельцев данных: business owner для метрик, data steward для качества, engineering owner для pipeline. |
| Glossary and metric definitions | Зафиксировать определения: партнёрский отель, активный отель, бронирование, отмена, выручка, дата отчёта. |
| Incident process | Для ошибок данных нужен процесс: регистрация, impact assessment, исправление, backfill, postmortem, коммуникация пользователям. |
| Change management | Изменения схемы источников, правил дедупликации, MDM и витрин проходят review и тесты до публикации. |
| Release gates | Новая витрина считается готовой только после DQ checks, reconciliation, lineage/docs и acceptance от владельца метрики. |

Итог: доверие восстанавливается, когда DWH становится прозрачной системой с измеримым качеством, а не набором таблиц без ответственности. Если пользователь видит свежесть, lineage, definitions, known issues и владельца данных, он может рационально оценивать, можно ли использовать конкретный отчёт для решения.

## Заключение

Общая логика решения: TripMate DWH должна сохранять историю, lineage и воспроизводимость на каждом шаге. RAW нужен для аудита, STG - для контроля и нормализации, DDS - для корректной бизнес-модели с SCD2 и фактами событий, MART/BI - для удобной отчётности. S3, Airflow, Python, dbt и BI решают разные задачи и не должны подменять друг друга. При добавлении новых источников нужно расширять архитектуру через source lineage, mapping и conformed DDS. Доверие пользователей появляется не автоматически после загрузки данных, а через постоянные DQ-проверки, reconciliation, SLA, lineage, glossary и владельцев данных.
