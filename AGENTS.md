# Codex Instructions for HSE DWH Exam

This file is the operating contract for Codex and other AI agents working in this repository.

## Mission

Build and maintain a reproducible HSE DWH exam repository that can be safely shared with the team. The project currently contains:

- a connection-check notebook: `monakhov_exam.ipynb`;
- exam/task source document: `Экзамен по курсу Базы данных и хранилища данных 2026.docx`;
- course notes: `docs/Шпаргалка_DWH_Airflow_DQ.md` and `docs/src/`;
- Python environment: `pyproject.toml`, `uv.lock`, `requirements.txt`;
- local service config: `docker-compose.local.yml`.

The long-term technical direction is a governed DWH workflow around S3 ingestion, RAW/STG/DDS/MART modeling, dbt transformations, Airflow orchestration, data-quality checks, notebooks, and BI-ready outputs.

## Non-Negotiable Safety Rules

- Never commit or package `.env`, `.venv/`, `.idea/`, `.git/`, cache folders, local exports, or generated secrets.
- Never print raw `.env` values, passwords, access keys, secret keys, tokens, or full DSNs in notebook outputs, logs, README snippets, PR text, or final summaries.
- Treat all external services from `.env` as production-like shared resources. Default to read-only checks unless the user explicitly asks for a write operation.
- Before changing files that may contain user work, inspect `git status --short`. Do not revert unrelated user changes.
- Keep `uv.lock` as the dependency source of truth. Regenerate `requirements.txt` only from `uv.lock`.
- Do not add `apache-airflow` to the default local environment unless the task explicitly requires local Airflow runtime. Managed Airflow is checked over HTTP/API.
- Do not create destructive database operations by default. No `drop`, `truncate`, broad `delete`, or schema overwrite without explicit approval and a backup/rerun plan.

## Project Source Of Truth

Use these files first:

- `README.md` for setup, packaging, and team handoff.
- `AGENTS.md` for agent behavior and validation gates.
- `docs/AI_AGENT_OPERATING_MODEL.md` for proposed roles, MCP tools, and skills.
- `docs/PROJECT_OPERATING_MODEL.md` for daily agent processes, task lifecycle, gates, and handoffs.
- `Экзамен по курсу Базы данных и хранилища данных 2026.docx` for exam requirements.
- `docs/Шпаргалка_DWH_Airflow_DQ.md` for course terminology and accepted DWH concepts.
- `.env.example` for the allowed shape of environment variables.

Do not use `.env` as documentation. Use it only locally for runtime checks, and mask values.

## Expected Engineering Style

- Prefer practical, small, reviewable changes.
- Preserve reproducibility: every new workflow should have commands in `README.md` or a project doc.
- Use explicit names for DWH layers: `raw`, `stg`, `dds`, `mart`.
- Make idempotency visible: `batch_id`, file registry, load status, checksums, watermarks, and rerun behavior should be part of designs.
- For TripMate-style DWH design, protect historical correctness of `partner_flg` with SCD Type 2 or an equivalent historical snapshot.
- For booking events, handle duplicates and ordering explicitly. Do not hide duplicates behind an unexplained `distinct`.
- Prefer `dbt` for SQL transformations and tests, Airflow for orchestration, Python for ingestion and service checks, and DataLens/BI tools for presentation.

## Repository Layout Rules

Recommended committed files and folders:

```text
README.md
AGENTS.md
requirements.txt
pyproject.toml
uv.lock
.python-version
.env.example
.gitignore
docker-compose.local.yml
monakhov_exam.ipynb
docs/
```

Recommended future folders if implementation grows:

```text
src/                 Python ingestion/helpers
tests/               Python tests
dbt/                 dbt project
dags/                Airflow DAGs
scripts/             safe CLI scripts
docs/architecture/   DWH design notes
docs/agents/         agent plans, handoffs, and operating docs
```

Generated folders that must stay uncommitted:

```text
.env
.venv/
.idea/
.ipynb_checkpoints/
dbt/target/
dbt/logs/
dbt/dbt_packages/
exports/
```

## Environment Commands

Preferred setup:

```bash
uv sync --locked --extra dbt --dev
uv run python -m ipykernel install --user --name hse-dwh-exam --display-name "Python 3.12 (hse_dwh_exam)"
```

Fallback setup:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name hse-dwh-exam --display-name "Python 3.12 (hse_dwh_exam)"
```

Regenerate `requirements.txt` only with:

```bash
uv export --locked --format requirements.txt --extra dbt --group dev \
  --no-emit-project --no-hashes --no-annotate \
  --output-file requirements.txt
```

## Validation Gates

Run the relevant subset before finalizing changes.

Baseline repository checks:

```bash
uv sync --locked --extra dbt --dev
uv run python --version
uv run dbt --version
uv run ruff --version
uv run pytest --version
uv run mypy --version
python3 -m json.tool monakhov_exam.ipynb >/dev/null
docker compose -f docker-compose.local.yml config --quiet
```

Notebook execution check if Jupyter is available:

```bash
jupyter nbconvert --to notebook --execute monakhov_exam.ipynb \
  --output /tmp/monakhov_exam.executed.ipynb \
  --ExecutePreprocessor.timeout=120
```

Secret scan principle:

- Check committed/shareable files for raw secrets from `.env` before packaging.
- It is acceptable for `.env.example` and `docker-compose.local.yml` to contain local demo credentials for local containers, but not real external credentials.

## Notebook Rules

- Notebook code must be restartable from a clean kernel.
- Use the kernel `Python 3.12 (hse_dwh_exam)` / `hse-dwh-exam`.
- Connection checks must be read-only.
- Mask secrets in all printed output.
- Keep explanatory markdown close to code cells.
- If outputs are committed, verify they do not contain raw `.env` values.

## DWH Design Rules

When answering or implementing exam tasks, prefer this conceptual shape:

```text
S3 -> RAW/ODS -> STG -> DDS -> MART/BI
```

Required design concerns:

- RAW is append-only and keeps source lineage.
- STG performs typing, normalization, deduplication, and validation.
- DDS uses retained/surrogate keys and source lineage.
- Historical dimensions use SCD Type 2 when historical reporting depends on changing attributes.
- Facts have explicit grain.
- Reruns are idempotent.
- DQ checks are part of the pipeline, not a manual afterthought.
- Multi-source designs must use `source_system_cd`, source-to-DWH mapping tables, and conformed dimensions.

## Agent Collaboration Protocol

For any non-trivial task, an agent should state:

- objective;
- assumptions;
- files it expects to touch;
- validation commands it will run;
- risks or blocked dependencies.

Every handoff or final answer should include:

- changed files;
- validation performed;
- remaining risks;
- next recommended action if one exists.

If several agents work in parallel, split ownership by files or responsibility. Agents must not overwrite each other's changes.

For non-trivial tasks, follow `docs/PROJECT_OPERATING_MODEL.md`: intake, triage, plan, execute, validate, review, handoff, and knowledge update.

## MCP And External Tool Policy

Current baseline: no MCP resources/templates are configured in this workspace.

Recommended rule for future MCP connectors:

- Use the minimum connector needed for the job.
- Prefer read-only scopes where possible.
- Do not expose `.env` secrets through MCP prompts, comments, tickets, docs, or chat messages.
- Record why a connector is needed in `docs/AI_AGENT_OPERATING_MODEL.md` before relying on it for regular work.
- For GitHub/Drive/Slack/Teams/Notion/Linear-style connectors, avoid syncing private credentials or raw data dumps into the repository.

## Definition Of Done

A change is done when:

- it solves the requested task;
- shareable files contain no raw secrets;
- setup instructions remain accurate;
- validation commands relevant to the change pass or failures are documented;
- generated artifacts are either intentionally committed or excluded by `.gitignore`;
- the final response names changed files and verification results.
