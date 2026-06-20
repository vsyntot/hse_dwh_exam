# HSE DWH Exam Environment

Репозиторий содержит окружение и проверочный ноутбук для экзаменационного проекта HSE DWH:

- `monakhov_exam.ipynb` - Jupyter-ноутбук с read-only проверками подключений из `.env`.
- `.env.example` - шаблон переменных окружения без секретов.
- `pyproject.toml` и `uv.lock` - основной способ воспроизвести Python-окружение через `uv`.
- `requirements.txt` - fallback для установки через `pip`.
- `docker-compose.local.yml` - локальные PostgreSQL и ClickHouse, если нужны локальные сервисы.
- `AGENTS.md` - правила работы Codex и AI-агентов в проекте.
- `docs/AI_AGENT_OPERATING_MODEL.md` - предлагаемая команда AI-агентов, MCP-инструменты и skills.
- `docs/PROJECT_OPERATING_MODEL.md` - ежедневные процессы команды агентов: lifecycle, gates, handoff, release.
- `docs/EXAM_TASKS_DETAILED_ANALYSIS.md` - детальный разбор экзаменационных заданий и требований.
- `docs/EXAM_WORK_PLAN.md` - детальный план работ по подготовке решения экзамена.
- `docs/EXAM_PROGRESS.md` - dashboard прогресса: сколько work packages и экзаменационных задач сделано/осталось.
- `docs/EXAM_EXECUTION_BACKLOG.md` - декомпозиция плана в исполняемый backlog.
- `docs/EXAM_AGENT_BRIEFS.md` - brief для ролей AI-агентов при подготовке ответа.
- `docs/EXAM_DECISION_LOG.md` - журнал ключевых архитектурных решений и допущений.
- `docs/EXAM_SCORING_CHECKLIST.md` - чеклист покрытия требований и баллов.
- `docs/EXAM_REVIEW_PROTOCOL.md` - порядок review перед финализацией ответа.
- `docs/EXAM_FINAL_ANSWER_DRAFT.md` - готовый к review/передаче финальный ответ.
- `docs/EXAM_FINAL_ANSWER_SIMPLIFIED.md` - компактная версия финального ответа, реалистичная для ручной подготовки за ограниченное время.
- `docs/reports/*.docx` - Word-версии полного и упрощённого финальных отчётов.
- `docs/diagrams/*.puml` - PlantUML-схемы, встроенные в финальный ответ.

## Что не коммитить

Нельзя добавлять в архив или git:

- `.env`
- `.venv/`
- `.idea/`
- `.pytest_cache/`, `.ruff_cache/`, `.mypy_cache/`
- любые файлы с паролями, access key, secret key и токенами

`.gitignore` уже настроен под эти правила. Если членам команды нужны реальные значения `.env`, передавайте их только отдельным защищённым каналом, не внутри репозитория.

## Требования

Рекомендуемое окружение:

- Python `3.12.x`; проект проверен на `3.12.3`.
- `uv` для основной установки.
- Docker Desktop опционально, только если нужно поднять локальные PostgreSQL/ClickHouse.
- PyCharm/JupyterLab/VS Code с поддержкой Jupyter для запуска ноутбука.

Проверить версии:

```bash
python3.12 --version
uv --version
docker --version
```

## Работа с Codex и AI-агентами

Перед изменениями в проекте AI-агенты должны прочитать:

- `AGENTS.md`
- `docs/AI_AGENT_OPERATING_MODEL.md`
- `docs/PROJECT_OPERATING_MODEL.md`
- `README.md`

Краткие правила:

- не выводить и не коммитить секреты из `.env`;
- использовать `uv.lock` как источник истины для зависимостей;
- выполнять read-only проверки подключений, если пользователь явно не запросил запись;
- документировать изменённые файлы и проверки;
- разделять ответственность агентов по файлам или слоям: notebook, ingestion, dbt, Airflow, DQ, release.

## Быстрый старт через uv

```bash
git clone <repo-url>
cd hse_dwh_exam

cp .env.example .env
# заполните .env реальными значениями, если их нет локально

uv sync --locked --extra dbt --dev
uv run python -m ipykernel install --user --name hse-dwh-exam --display-name "Python 3.12 (hse_dwh_exam)"
```

После этого откройте `monakhov_exam.ipynb` и выберите kernel:

```text
Python 3.12 (hse_dwh_exam)
```

Проверка базовых CLI:

```bash
uv run python --version
uv run dbt --version
uv run ruff --version
uv run pytest --version
uv run mypy --version
```

## Установка через pip

Если `uv` недоступен, используйте `requirements.txt`:

```bash
python3.12 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name hse-dwh-exam --display-name "Python 3.12 (hse_dwh_exam)"
```

На Windows активация окружения отличается:

```powershell
.venv\Scripts\Activate.ps1
```

## Переменные окружения

1. Скопируйте шаблон:

```bash
cp .env.example .env
```

2. Заполните значения для внешних сервисов:

- `HSE_DWH_S3_ACCESS_KEY`
- `HSE_DWH_S3_SECRET_KEY`
- `HSE_DWH_AIRFLOW_BASE_URL`
- `HSE_DWH_AIRFLOW_USER`
- `HSE_DWH_AIRFLOW_PASSWORD`
- `HSE_DWH_CLICKHOUSE_HOST`
- `HSE_DWH_CLICKHOUSE_PORT`
- `HSE_DWH_CLICKHOUSE_USER`
- `HSE_DWH_CLICKHOUSE_PASSWORD`
- alias-переменные ClickHouse с префиксом `POLINSKAYA_POPOV_MONAHOV_ADAMOV_`

3. Не выводите `.env` целиком в чат, PR или скриншоты.

## Локальные сервисы Docker

Если нужны локальные PostgreSQL и ClickHouse:

```bash
docker compose -f docker-compose.local.yml up -d
docker compose -f docker-compose.local.yml ps
```

Проверка конфигурации без запуска контейнеров:

```bash
docker compose -f docker-compose.local.yml config --quiet
```

Важно: в `docker-compose.local.yml` заданы фиксированные имена контейнеров `hse_dwh_postgres` и `hse_dwh_clickhouse`, а также порты `55432`, `18123`, `19000`. Если у вас уже запущен другой проект с такими контейнерами или портами, будет конфликт. В этом случае остановите старые контейнеры или переименуйте контейнеры/порты локально.

## Запуск ноутбука

В PyCharm/JupyterLab:

1. Откройте `monakhov_exam.ipynb`.
2. Выберите kernel `Python 3.12 (hse_dwh_exam)`.
3. Запустите все ячейки.

Ноутбук делает только read-only проверки:

- PostgreSQL через `HSE_DWH_POSTGRES_DSN`.
- PostgreSQL через `DBT_POSTGRES_*`.
- S3 bucket с учебными данными.
- S3 bucket для Airflow DAG.
- URL airports CSV.
- Airflow health endpoint.
- ClickHouse через основные переменные.
- ClickHouse через alias-переменные Airflow.
- наличие DataLens-таблиц в ClickHouse.

В выводе ноутбука пароли, access key, secret key и DSN маскируются.

Если в системе есть `jupyter nbconvert`, можно выполнить smoke-test из терминала:

```bash
jupyter nbconvert --to notebook --execute monakhov_exam.ipynb \
  --output /tmp/monakhov_exam.executed.ipynb \
  --ExecutePreprocessor.timeout=120
```

## Обновление requirements.txt

`uv.lock` - источник истины. Если меняются зависимости в `pyproject.toml`, обновите lock и requirements:

```bash
uv lock
uv export --locked --format requirements.txt --extra dbt --group dev \
  --no-emit-project --no-hashes --no-annotate \
  --output-file requirements.txt
```

В `requirements.txt` намеренно не включён `apache-airflow`: проект проверяет managed Airflow по HTTP API, локально поднимать Airflow для ноутбука не нужно.

## Чек-лист перед упаковкой и отправкой команде

```bash
git status --short
python3 -m json.tool monakhov_exam.ipynb >/dev/null
uv sync --locked --extra dbt --dev
uv run python -m ipykernel install --user --name hse-dwh-exam --display-name "Python 3.12 (hse_dwh_exam)"
docker compose -f docker-compose.local.yml config --quiet
```

Проверьте, что в `git status --short` нет `.env` и `.venv/`.

Архив без локальных секретов и кэшей можно собрать так:

```bash
zip -r hse_dwh_exam.zip . \
  -x ".git/*" \
  -x ".venv/*" \
  -x ".env" \
  -x ".idea/*" \
  -x "__pycache__/*" \
  -x ".pytest_cache/*" \
  -x ".ruff_cache/*" \
  -x ".mypy_cache/*" \
  -x ".DS_Store"
```

Минимальный состав для отправки:

- `README.md`
- `AGENTS.md`
- `docs/AI_AGENT_OPERATING_MODEL.md`
- `docs/PROJECT_OPERATING_MODEL.md`
- `requirements.txt`
- `pyproject.toml`
- `uv.lock`
- `.python-version`
- `.env.example`
- `.gitignore`
- `docker-compose.local.yml`
- `monakhov_exam.ipynb`
- `docs/`, если нужны исходные материалы курса
