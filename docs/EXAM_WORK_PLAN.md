# План работ по решению экзаменационных задач 2026

Источник задания: `Экзамен по курсу Базы данных и хранилища данных 2026.docx`.

Базовый анализ: `docs/EXAM_TASKS_DETAILED_ANALYSIS.md`.

Operating model: `docs/PROJECT_OPERATING_MODEL.md`.

Цель этого документа - дать команде AI-агентов чёткий, но гибкий план подготовки сильного решения по всем пяти задачам экзамена. Это не финальный ответ и не план немедленной реализации DWH в коде. Это рабочий план: кто что делает, в каком порядке, какие артефакты создаются, как проверяется полнота и качество ответа.

## 1. Цель Работ

Подготовить финальное решение экзаменационных задач, которое:

- полностью отвечает на все пункты задания;
- использует терминологию курса: RAW/ODS, STG, DDS, MART, SCD, ETL/ELT, Airflow, dbt, Data Quality;
- показывает архитектурное мышление, а не только перечень таблиц;
- явно раскрывает историчность `partner_flg`, дедупликацию booking events, idempotency, data contract, multi-source integration и доверие пользователей;
- достаточно детально для высокой оценки, но не перегружено нерелевантным production-кодом.

## 2. Основной Deliverable

Главный артефакт:

```text
docs/EXAM_FINAL_ANSWER_DRAFT.md
```

Он должен содержать финальный ответ по задачам 1-5 в формате, готовом к передаче/переносу в экзаменационный документ.

Дополнительные артефакты по необходимости:

| Артефакт | Обязательность | Назначение |
|---|---|---|
| `docs/EXAM_FINAL_ANSWER_DRAFT.md` | Обязателен | Полный финальный ответ |
| `docs/EXAM_SCORING_CHECKLIST.md` | Желателен | Матрица покрытия требований и баллов |
| `docs/architecture/tripmate_dwh_design.md` | Опционален | Расширенное архитектурное приложение |
| `docs/architecture/ADR-0001-tripmate-history.md` | Опционален | Решение по SCD2/истории `partner_flg` |
| Диаграмма слоёв | Опциональна | Визуализация `S3 -> RAW -> STG -> DDS -> MART` |

## 3. Scope Boundary

В рамках этого плана делаем:

- проектируем ответ;
- формулируем архитектуру;
- описываем таблицы, процессы, риски и инструменты;
- готовим проверочный чеклист полноты.

В рамках этого плана не делаем без отдельного запроса:

- полноценный dbt-проект;
- Airflow DAGs;
- реальные DDL/migrations;
- загрузку данных в БД;
- запись в S3, ClickHouse, PostgreSQL или Airflow;
- изменение `.env` или внешних сервисов.

## 4. Команда Агентов И Ответственность

| Агент | Ответственность В Этом Плане | Основной Output |
|---|---|---|
| Product/Exam Lead | Держит структуру ответа, баллы, полноту покрытия формулировок | План ответа, scoring checklist, финальная сборка |
| DWH Architect | Прорабатывает задачи 1 и 4: слои, таблицы, ключи, SCD, multi-source | Архитектурные секции ответа |
| Data Quality/Governance Agent | Прорабатывает задачи 2 и 5: data contract, DQ, trust, SLA, lineage | Риски поставки, trust model |
| dbt/SQL Engineer | Прорабатывает задачу 3 и SQL/dbt-части задачи 1 | Раздел инструментов и dbt-применения |
| Airflow Orchestration Engineer | Прорабатывает orchestration, batch windows, reruns, retries | Airflow/process sections |
| Notebook/Analytics Agent | При необходимости проверяет/иллюстрирует подключения или существующие notebook artifacts | Evidence notes, если нужны |
| Release/Packaging Agent | Финальная вёрстка, ссылки, проверка артефактов | Готовый markdown и checklist |
| Security/Privacy Reviewer | Проверяет отсутствие секретов и опасных действий | Secret scan, safety notes |

Для текущего объёма один Codex-сеанс может исполнять все роли последовательно. Параллелить имеет смысл только если задача разрастётся до кода/dbt/Airflow.

## 5. Логика Выполнения

Работа идёт не строго по номерам задач, а по зависимостям.

```text
Общая архитектурная рамка
  -> Задача 1: базовая DWH-модель TripMate
  -> Задача 2: требования к S3/data contract из рисков задачи 1
  -> Задача 3: инструменты для реализации процесса из задачи 1
  -> Задача 4: расширение архитектуры задачи 1 на второй источник
  -> Задача 5: эксплуатация и доверие на основе DQ/lineage из всех задач
  -> Финальная сборка и scoring review
```

Почему так:

- задача 2 зависит от проблем, найденных в задаче 1;
- задача 3 должна ссылаться на решение задачи 1, а не быть общим списком инструментов;
- задача 4 проверяет, насколько задача 1 была готова к multi-source;
- задача 5 опирается на DQ, lineage, SLA и ownership, которые появляются во всех предыдущих задачах.

## 6. Work Breakdown Structure

| ID | Work Package | Lead | Inputs | Output | Acceptance Criteria |
|---|---|---|---|---|---|
| EXAM-00 | Зафиксировать тезис всего решения | Product/Exam Lead | Exam doc, detailed analysis | 5-7 ключевых тезисов ответа | Есть единая линия: история, lineage, trust |
| EXAM-01 | Спроектировать DWH-слои для TripMate | DWH Architect | Task 1, course notes | RAW/STG/DDS/MART table plan | Покрыты city, hotel, booking, control tables |
| EXAM-02 | Описать SCD/history для hotel | DWH Architect | `partner_flg` requirement | SCD2 explanation | Ясно, почему Type 1 неверен для истории |
| EXAM-03 | Описать booking fact model | DWH Architect + dbt/SQL Engineer | Booking event statement | Event fact, current fact, dedup rules | Есть grain, event key, ordering, dedup |
| EXAM-04 | Описать ETL methods | Data Ingestion + dbt/SQL + Airflow | Layer plan | Append/upsert/delete+insert/SCD2 methods | Для каждого слоя указан метод загрузки |
| EXAM-05 | Сформулировать S3/data contract fixes | DQ/Governance | Task 2, EXAM-01..04 | Requirements to TripMate | Есть immutable batch, manifest, schema, ordering |
| EXAM-06 | Сопоставить инструменты курса | dbt/SQL + Airflow | Task 3, EXAM-04 | Tool matrix | Airflow/dbt/Python/BI роли не перепутаны |
| EXAM-07 | Спроектировать multi-source extension | DWH Architect | Task 4, EXAM-01 | Source mapping and conformed DDS | Есть `source_system_cd`, mapping, risks |
| EXAM-08 | Описать trust recovery model | DQ/Governance | Task 5, course notes | DQ/lineage/SLA/incident answer | Есть не только проверки, но процесс доверия |
| EXAM-09 | Собрать финальный ответ | Product/Exam Lead | EXAM-01..08 | `EXAM_FINAL_ANSWER_DRAFT.md` | Ответ читается как единое решение |
| EXAM-10 | Провести scoring review | Product/Exam Lead + Reviewer | Final draft | `EXAM_SCORING_CHECKLIST.md` or checklist section | Все подпункты задания покрыты |
| EXAM-11 | Финальная редактура | Release Agent | Final draft/checklist | Clean final text | Нет лишней воды, нет противоречий |

## 7. Детальный План По Задачам

### 7.1 Задача 1: Хранилище данных TripMate

Цель: описать, как организовать загрузку данных из S3 в реляционное многослойное DWH.

#### Шаги Работы

| Step | Что Сделать | Зачем |
|---|---|---|
| 1 | Переписать кратко исходные свойства `city`, `hotel`, `booking` | Зафиксировать разные типы поставки |
| 2 | Выбрать слои: RAW/ODS, STG, DDS, MART + control schema | Показать многослойную архитектуру |
| 3 | Сформировать список объектов БД | Выполнить прямое требование задачи |
| 4 | Для каждой таблицы указать назначение | Выполнить прямое требование задачи |
| 5 | Описать DWH-структурные поля: keys, source lineage, batch, validity | Показать особенности ХД |
| 6 | Обосновать SCD2 для `hotel.partner_flg` | Главный hidden requirement |
| 7 | Описать booking event dedup | Явно заявленная проблема дублей |
| 8 | Описать partner hotel count as-of logic | Нужна историческая корректность отчёта |
| 9 | Описать ETL между слоями и методы загрузки | Выполнить прямое требование задачи |
| 10 | Добавить DQ checks и idempotency | Показать production-grade мышление |

#### Обязательные Содержательные Блоки

| Блок | Должен Быть В Ответе |
|---|---|
| Объекты БД | `etl.load_batch`, `etl.file_registry`, RAW tables, STG tables, DDS dims/facts, MART |
| City | Dimension/reference, source key, DWH key, Type 1 or justified Type 2 |
| Hotel | SCD2 dimension because `partner_flg` changes over time |
| Booking | Event fact + optional current-state fact, deterministic dedup |
| Partner count | As-of join or daily city partner-count snapshot |
| Methods | RAW append, STG delete+insert per batch, DDS upsert/SCD2/insert events, MART incremental/delete+insert |
| Idempotency | `batch_id`, file registry, unique constraints, rerun behavior |
| DQ | uniqueness, not null, relationships, accepted values, no overlapping SCD windows |

#### Acceptance Criteria

Задача 1 считается готовой, если ответ явно отвечает на четыре пункта из формулировки:

- какие объекты БД создать;
- назначение каждой таблицы;
- важные для ХД особенности структуры;
- ETL-процедуры и методы загрузки.

Дополнительный критерий качества: ответ не допускает исторически неверный расчёт partner hotel count.

### 7.2 Задача 2: Встреча С Командой TripMate

Цель: сформулировать, какие изменения нужны в процессе отправки данных в S3.

#### Шаги Работы

| Step | Что Сделать | Зачем |
|---|---|---|
| 1 | Перечислить риски текущей поставки | Обосновать, почему процесс нужно менять |
| 2 | Разделить “S3 как технология” и “delivery contract” | Не критиковать S3 без причины |
| 3 | Описать immutable batch layout | Убрать проблему перезаписи |
| 4 | Описать manifest/checksum/control totals | Обеспечить полноту и атомарность |
| 5 | Описать schema contract | Защититься от schema drift |
| 6 | Описать booking event requirements | Решить дедуп/ordering |
| 7 | Описать retention/backfill/SLA/late data | Поддержать эксплуатацию |

#### Обязательные Содержательные Блоки

| Блок | Должен Быть В Ответе |
|---|---|
| Позиция | Да, процесс нужно формализовать/изменить |
| Не перезаписывать | Immutable prefixes по датам/batch_id |
| Готовность batch | `_SUCCESS` или manifest |
| Manifest | files, row counts, checksum, schema version, extract timestamp |
| Booking | event_id/version/order timestamp/duplicate semantics |
| Hotel history | effective timestamp или надёжные snapshot-версии |
| SLA | Когда batch считается готовым |
| Retention | Возможность rerun/backfill |

#### Acceptance Criteria

Ответ должен объяснять не только “что попросить”, но и “какой риск это снимает”.

### 7.3 Задача 3: Инструменты ETL И Отчётности

Цель: выбрать инструменты курса для ingestion, transformations и reporting.

#### Шаги Работы

| Step | Что Сделать | Зачем |
|---|---|---|
| 1 | Составить этапы процесса из задачи 1 | Не отвечать абстрактно |
| 2 | Назначить Airflow на orchestration | Расписание, зависимости, retries, observability |
| 3 | Назначить Python/S3/DB connector на ingestion | dbt не должен читать файлы из S3 |
| 4 | Назначить dbt на SQL transformations | Models, refs, tests, snapshots, docs |
| 5 | Назначить BI/DataLens на dashboards | Отделить отчётность от DWH logic |
| 6 | Опционально упомянуть ClickHouse serving | Если нужны быстрые витрины |

#### Tool Matrix Для Финального Ответа

| Этап | Инструмент | Как Применяется |
|---|---|---|
| S3 -> RAW | Airflow + Python/boto3/DB connector | DAG ждёт batch, Python валидирует manifest и грузит RAW |
| RAW/STG/DDS/MART | dbt | SQL models, snapshots/SCD2, incremental, tests |
| Orchestration | Airflow | Schedule, dependencies, retries, alerts, data interval |
| DQ | dbt tests + SQL checks | unique/not null/relationships/freshness/reconciliation |
| BI | DataLens | Dashboards over marts |
| Fast serving | ClickHouse optional | Published aggregate marts for fast BI |

#### Acceptance Criteria

Ответ не должен смешивать роли инструментов. Критично: dbt не ingestion tool, Airflow не место для бизнес-SQL, BI не должен быть основным слоем трансформаций.

### 7.4 Задача 4: Новый Источник

Цель: описать, как архитектура меняется при подключении второго источника с теми же бизнес-данными, но другими ID и форматом.

#### Шаги Работы

| Step | Что Сделать | Зачем |
|---|---|---|
| 1 | Зафиксировать проблему source-specific identifiers | Главная причина изменений |
| 2 | Описать source-specific RAW/STG | Новый формат нельзя сразу класть в DDS |
| 3 | Ввести canonical STG | Нормализация к единому контракту |
| 4 | Ввести `source_system_cd` | Lineage и устранение ID collisions |
| 5 | Ввести mapping tables | Source keys -> retained DWH keys |
| 6 | Описать conformed dimensions/facts | Единые отчёты по двум источникам |
| 7 | Описать MDM/golden record rules | Разрешение конфликтов между источниками |
| 8 | Описать изменения marts | Unified metrics + source transparency |
| 9 | Перечислить риски | Выполнить прямое требование задачи |

#### Обязательные Содержательные Блоки

| Блок | Должен Быть В Ответе |
|---|---|
| RAW/STG | Отдельные source-specific tables/processes |
| Keys | `source_system_cd`, source business key, retained/surrogate key |
| Mapping | `map_city_source_to_rk`, `map_hotel_source_to_rk`, `map_user_source_to_rk`, `map_booking_source_to_rk` |
| Conformed DDS | Unified city/hotel/user/booking dimensions/facts |
| Marts | Rebuild over unified DDS, source filters, coverage indicators |
| DQ | Cross-source duplicate checks, status/currency/timezone normalization |
| Risks | ID collisions, duplicates, semantic mismatch, SLA, privacy, history recalculation |

#### Acceptance Criteria

Ответ должен ясно показать: второй источник нельзя просто append-нуть в существующие DDS-таблицы по его ID.

### 7.5 Задача 5: Эксплуатация И Доверие

Цель: объяснить, как исправить недоверие пользователей к реализованному DWH.

#### Шаги Работы

| Step | Что Сделать | Зачем |
|---|---|---|
| 1 | Дать позицию: да, исправить можно | Прямой ответ на вопрос |
| 2 | Объяснить, что доверие требует evidence | Не “убеждать”, а показывать качество |
| 3 | Описать DQ checks | Техническая база доверия |
| 4 | Описать reconciliation/freshness/SLA | Данные должны быть проверяемыми и актуальными |
| 5 | Описать lineage/docs/glossary | Пользователи должны понимать происхождение и определения |
| 6 | Описать ownership/incidents | Нужен процесс, не только тесты |
| 7 | Описать certified marts/DQ dashboard | Пользовательский способ видеть trusted data |

#### Обязательные Содержательные Блоки

| Блок | Должен Быть В Ответе |
|---|---|
| DQ automation | not null, unique, relationships, accepted values, freshness |
| Reconciliation | Row counts/key metrics vs source control totals |
| Lineage | mart -> DDS -> STG -> RAW -> S3 |
| Glossary | Единые определения booking, cancellation, partner hotel, revenue |
| SLA/freshness | Когда данные готовы и насколько актуальны |
| Ownership | Data owners/stewards |
| Incident process | Alert, diagnose, fix, postmortem |
| Certified marts | Рекомендованные доверенные наборы данных |

#### Acceptance Criteria

Ответ должен быть не про разовую ручную проверку, а про устойчивый процесс доверия к данным.

## 8. Интеграционный План Финального Ответа

После подготовки секций по задачам нужно собрать единый текст.

### 8.1 Единая Линия Ответа

Финальный ответ должен повторять одну архитектурную логику:

```text
Надёжная batch-поставка -> RAW lineage -> STG validation/dedup -> DDS history/keys -> MART reporting -> DQ/trust
```

Если разные задачи дают противоречивые решения, финальный ответ нужно привести к одной модели.

### 8.2 Рекомендуемый Порядок В Финальном Документе

1. Короткое вводное утверждение: используется слоистая DWH-архитектура.
2. Задача 1: основной дизайн.
3. Задача 2: что нужно исправить в source delivery.
4. Задача 3: какие инструменты реализуют этот дизайн.
5. Задача 4: как дизайн расширяется на второй источник.
6. Задача 5: как обеспечить доверие при эксплуатации.
7. Короткое заключение: история, lineage, качество и воспроизводимость.

### 8.3 Баланс Детальности

Нужно избегать двух крайностей:

| Ошибка | Как Исправить |
|---|---|
| Слишком поверхностно: “создать city/hotel/booking” | Добавить слои, методы загрузки, SCD, dedup |
| Слишком production-heavy: много DDL без объяснений | Оставить архитектурные объекты и назначение, без подробной схемы |

Формулировка задания по задаче 1 говорит “без подробного описания схемы”, поэтому DDL должен быть либо отсутствовать, либо идти как очень краткий псевдо-список полей, только если помогает объяснить DWH-особенности.

## 9. Scoring Checklist

Перед финализацией пройти чеклист.

### 9.1 Task 1 Checklist

| Check | Status |
|---|---|
| Указаны RAW/STG/DDS/MART/control objects | TODO |
| Для каждой таблицы описано назначение | TODO |
| `tripmate_hotel.partner_flg` решён через SCD2/исторический snapshot | TODO |
| Booking events дедуплицируются детерминированно | TODO |
| Есть fact grain для booking | TODO |
| Есть partner hotel count historical/as-of logic | TODO |
| Указаны ETL methods между слоями | TODO |
| Есть batch/file registry/idempotency | TODO |
| Есть DQ checks | TODO |

### 9.2 Task 2 Checklist

| Check | Status |
|---|---|
| Есть позиция: процесс S3 нужно формализовать/изменить | TODO |
| Есть immutable batch prefixes | TODO |
| Есть manifest/checksum/row counts | TODO |
| Есть schema version/data contract | TODO |
| Есть booking event id/order/version requirements | TODO |
| Есть retention/backfill/SLA/late data | TODO |
| Есть delete/disappearance semantics для snapshots | TODO |

### 9.3 Task 3 Checklist

| Check | Status |
|---|---|
| Airflow назначен на orchestration | TODO |
| Python/S3/DB connector назначен на ingestion | TODO |
| dbt назначен на transformations/tests/docs/snapshots | TODO |
| BI/DataLens назначен на reporting | TODO |
| Tool roles не перепутаны | TODO |
| Указано применение к TripMate flow | TODO |

### 9.4 Task 4 Checklist

| Check | Status |
|---|---|
| Описаны source-specific RAW/STG для нового источника | TODO |
| Введён `source_system_cd` | TODO |
| Введены source-to-DWH mapping tables | TODO |
| Введены retained/surrogate keys | TODO |
| Описаны conformed dimensions/facts | TODO |
| Описаны изменения marts | TODO |
| Описаны DQ/process changes | TODO |
| Перечислены интеграционные риски | TODO |

### 9.5 Task 5 Checklist

| Check | Status |
|---|---|
| Дан прямой ответ: доверие можно восстановить | TODO |
| Есть automated DQ checks | TODO |
| Есть reconciliation | TODO |
| Есть freshness/SLA monitoring | TODO |
| Есть lineage/docs/glossary | TODO |
| Есть ownership/stewardship | TODO |
| Есть incident process | TODO |
| Есть certified marts/DQ dashboard | TODO |

## 10. Review Gates

### 10.1 Content Review

Reviewer: Product/Exam Lead.

Проверить:

- все пять задач отвечены;
- нет ухода в нерелевантный production-код;
- финальный текст читается как единое решение;
- все требования формулировки закрыты.

### 10.2 Architecture Review

Reviewer: DWH Architect.

Проверить:

- правильность слоёв;
- корректность SCD2;
- fact grain;
- idempotency;
- multi-source readiness.

### 10.3 Governance Review

Reviewer: Data Quality/Governance Agent.

Проверить:

- data contract;
- DQ checks;
- reconciliation;
- trust model;
- incident process.

### 10.4 Tooling Review

Reviewer: dbt/SQL + Airflow agents.

Проверить:

- Airflow/dbt/Python/BI роли не смешаны;
- dbt не заявлен как ingestion tool;
- Airflow не заявлен как SQL transformation engine;
- BI не держит core DWH logic.

### 10.5 Release Review

Reviewer: Release/Packaging Agent.

Проверить:

- markdown читаемый;
- ссылки работают;
- финальный документ включён в README при необходимости;
- нет секретов;
- есть понятные next steps.

## 11. Риски И Митигирующие Действия

| Risk | Impact | Mitigation |
|---|---|---|
| Ответ получится слишком общим | Потеря баллов по задаче 1 | Использовать table/object inventory и ETL methods |
| Забудем историю `partner_flg` | Критическая ошибка в задаче 1 | Отдельный блок SCD2 и partner count as-of |
| Смешаем роли инструментов | Потеря баллов в задаче 3 | Tool boundary matrix |
| Multi-source ответ будет слишком поверхностным | Потеря баллов в задаче 4 | Обязательно mapping tables + retained keys |
| Задача 5 будет звучать как “добавить тесты” | Неполный ответ | Добавить lineage, SLA, ownership, incident process |
| Финальный ответ будет слишком длинным | Трудно читать/оценивать | Сначала полный draft, потом редактура до компактной версии |
| Агент случайно включит секреты | Security issue | Secret scan по shareable files |

## 12. Рекомендуемая Последовательность Следующих Действий

1. Создать `docs/EXAM_FINAL_ANSWER_DRAFT.md`.
2. Написать Task 1 как самый важный и объёмный раздел.
3. На основе Task 1 написать Task 2 и Task 3.
4. Расширить Task 1 до Task 4 multi-source architecture.
5. Завершить Task 5 trust/governance ответом.
6. Пройти scoring checklist.
7. Отредактировать финальный текст на связность и отсутствие лишней детализации.
8. При необходимости обновить архив для команды.

## 13. Definition Of Done Для Всего Экзаменационного Решения

Работа считается завершённой, когда:

- создан `docs/EXAM_FINAL_ANSWER_DRAFT.md`;
- все 5 задач покрыты;
- scoring checklist закрыт;
- ответ использует термины курса;
- нет противоречий между задачами;
- нет сырых секретов в shareable files;
- финальный текст можно передать человеку без дополнительного контекста.

## 14. Минимальный Итоговый План Для Быстрого Исполнения

Если времени мало, сделать только это:

1. Написать Task 1 через таблицу объектов и ETL methods.
2. Написать Task 2 через список S3/data contract fixes.
3. Написать Task 3 через tool matrix.
4. Написать Task 4 через source_system + mapping + conformed DDS + risks.
5. Написать Task 5 через DQ + lineage + SLA + ownership + incidents.
6. Проверить checklist.

Это даст полный, связный и оценочно сильный ответ без лишней реализации.
