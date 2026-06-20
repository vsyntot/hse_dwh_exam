# AI Agent Operating Model

This document proposes a practical AI-agent team, MCP/tooling setup, and reusable skills for developing the HSE DWH exam repository.

For the day-to-day process model, use `docs/PROJECT_OPERATING_MODEL.md`. This file defines roles and tools; `PROJECT_OPERATING_MODEL.md` defines lifecycle, gates, handoffs, and release process.

## Current State

The repository is currently a reproducible exam workspace, not a full production DWH codebase yet.

Existing assets:

- `monakhov_exam.ipynb` validates connections from `.env`.
- `README.md` documents setup, requirements, Jupyter, Docker, and packaging.
- `AGENTS.md` defines Codex instructions and safety rules.
- `docs/PROJECT_OPERATING_MODEL.md` defines the flexible project process.
- `pyproject.toml`, `uv.lock`, and `requirements.txt` define Python dependencies.
- `docker-compose.local.yml` defines local PostgreSQL and ClickHouse services.
- `Экзамен по курсу Базы данных и хранилища данных 2026.docx` contains the exam tasks.
- `docs/Шпаргалка_DWH_Airflow_DQ.md` captures course concepts: RAW/STG/DDS/MART, SCD, ETL, Airflow, dbt, data quality.

Current MCP baseline:

- No MCP resources are configured in this workspace.
- No MCP resource templates are configured in this workspace.

Implication: the first phase should rely on local files, terminal commands, and explicit user-provided context. External connectors should be added only when they remove real coordination friction.

## Recommended Agent Team

| Agent | Mission | Owns | Typical Outputs | Validation |
|---|---|---|---|---|
| Product/Exam Lead | Keep the work aligned with exam scoring and team deliverables | Exam task interpretation, acceptance criteria, answer structure | Task breakdown, scoring checklist, final answer outline | Cross-check against exam doc and course notes |
| DWH Architect | Design the warehouse model | RAW/STG/DDS/MART, facts, dimensions, SCD, keys, lineage | Architecture notes, schema sketches, ETL flow | Review for idempotency, history, multi-source readiness |
| Data Ingestion Engineer | Design and implement source loading | S3 ingestion, file registry, batch metadata, RAW loading | Python scripts, load metadata tables, safe rerun logic | Unit tests, dry runs, row counts, checksum checks |
| dbt/SQL Engineer | Build transformation layer | STG, DDS, MART SQL models, dbt tests, docs | dbt models, schema.yml, tests, lineage docs | `dbt build`, `dbt test`, SQL review |
| Airflow Orchestration Engineer | Turn workflows into reliable DAGs | DAGs, retries, sensors, schedules, alerts | Airflow DAGs, runbooks | DAG parse, dry run, dependency review |
| Data Quality/Governance Agent | Make data trustworthy | DQ rules, reconciliation, freshness, issue routing | DQ checklist, dbt tests, observability plan | DQ test run, incident scenarios |
| Notebook/Analytics Agent | Keep notebooks useful and safe | Jupyter notebooks, connection checks, exploratory outputs | Executable notebooks with masked secrets | `json.tool`, `nbconvert --execute`, secret scan |
| Release/Packaging Agent | Prepare shareable repo artifacts | README, requirements, archive, `.gitignore` | Team zip, setup docs, release checklist | unzip test, `uv sync`, `pip` dry-run, secret scan |
| Security/Privacy Reviewer | Prevent accidental leakage | Secrets, credentials, env handling, external connectors | Security notes, redaction checks | scan shareable files, review MCP scopes |

For this small repository, these can be logical roles handled by one or two Codex sessions. Use actual parallel agents only when tasks have cleanly separated ownership.

## Suggested Workflows

### 1. Exam Answer Development

```text
Product/Exam Lead
  -> DWH Architect
  -> Data Quality/Governance Agent
  -> Notebook/Analytics Agent if evidence checks are needed
  -> Release/Packaging Agent
```

Expected artifacts:

- structured task answer in `docs/` or notebook markdown;
- diagrams or tables if useful;
- validation notes for assumptions.

### 2. DWH Implementation Track

```text
DWH Architect
  -> Data Ingestion Engineer
  -> dbt/SQL Engineer
  -> Airflow Orchestration Engineer
  -> Data Quality/Governance Agent
  -> Release/Packaging Agent
```

Expected artifacts:

- `src/` ingestion helpers;
- `dbt/` project with models/tests;
- `dags/` Airflow DAGs;
- `docs/architecture/` notes;
- validation scripts and runbooks.

### 3. Notebook/Connection Track

```text
Notebook/Analytics Agent
  -> Security/Privacy Reviewer
  -> Release/Packaging Agent
```

Expected artifacts:

- executable notebook;
- masked outputs;
- reproducible kernel setup;
- archive-safe validation.

## MCP Tooling Recommendations

Current recommendation: do not add all connectors at once. Add them in this order only when needed.

| Priority | MCP/Connector | Why Use It | Access Level | When To Add |
|---:|---|---|---|---|
| 1 | GitHub | Issues, PRs, reviews, release notes, team handoff | Repo-scoped, least privilege | When the repository is pushed to GitHub |
| 2 | Google Drive or SharePoint | Course documents, team docs, shared exam materials | Read-only first | When docs are maintained outside git |
| 3 | Slack or Teams | Agent summaries, review requests, incident-style updates | Specific channels only | When team coordination moves to chat |
| 4 | Notion or Linear | Task board, decisions, ownership, acceptance criteria | Workspace/project scoped | When tasks outgrow README/checklists |
| 5 | Database MCP for PostgreSQL/ClickHouse | Schema inspection and read-only query assistance | Read-only user only | Only after credentials and scopes are controlled |
| 6 | S3/Object Storage MCP | Inspect buckets, manifests, and prefixes | Read-only unless explicitly needed | If S3 exploration becomes repetitive |

Avoid or delay:

- broad email/calendar connectors for this project unless coordination explicitly requires them;
- write-enabled DB connectors without a separate read-only mode;
- any connector that would expose `.env` values to chat transcripts or external logs.

## Proposed Skills

These are reusable skills worth creating if the project grows beyond the current notebook/repo setup.

| Skill | Purpose | Trigger Examples |
|---|---|---|
| `hse-dwh-exam-analysis` | Analyze exam tasks and produce scoring-oriented answers | “разбери задачу”, “составь ответ на экзамен” |
| `dwh-layered-modeling` | Design RAW/STG/DDS/MART schemas, SCD, facts, dimensions | “спроектируй хранилище”, “добавь источник” |
| `dbt-dwh-implementation` | Build dbt models, tests, snapshots, docs | “создай dbt модели”, “добавь тесты dbt” |
| `airflow-dwh-orchestration` | Design DAGs, sensors, retries, data intervals | “сделай DAG”, “оркестрируй загрузку” |
| `data-quality-governance` | Add DQ checks, reconciliation, freshness, incident handling | “проверь качество”, “почему пользователи не доверяют” |
| `notebook-connection-validation` | Build safe executable notebooks with masked secrets | “проверь подключения”, “сделай notebook” |
| `repo-release-packaging` | Prepare shareable archives and release checklists | “упакуй проект”, “подготовь для команды” |
| `mcp-access-review` | Review connector scopes and safety before adding MCP tools | “подключи GitHub/Drive/Slack”, “какой MCP нужен” |

Initial practical choice: create only project docs first. Create actual Codex skills later when the same workflow repeats at least twice.

## Agent Operating Rules

### Planning

Every non-trivial task should start with:

- objective;
- expected files touched;
- assumptions;
- validation plan.

### Ownership

Use disjoint ownership when multiple agents work at once:

- DWH Architect owns `docs/architecture/` and design decisions.
- Data Ingestion Engineer owns `src/`, ingestion scripts, and load metadata.
- dbt/SQL Engineer owns `dbt/`.
- Airflow Engineer owns `dags/`.
- Notebook Agent owns `*.ipynb`.
- Release Agent owns `README.md`, `requirements.txt`, packaging scripts/checklists.

### Handoffs

Each agent handoff should include:

- changed files;
- commands run;
- results;
- assumptions;
- remaining risks;
- next recommended owner.

### Review Gates

Before sharing work with the team:

```bash
git status --short
python3 -m json.tool monakhov_exam.ipynb >/dev/null
uv sync --locked --extra dbt --dev
uv run python --version
uv run dbt --version
uv run ruff --version
uv run pytest --version
uv run mypy --version
docker compose -f docker-compose.local.yml config --quiet
```

For packaged archives, also perform:

- unzip into `/tmp`;
- run `uv sync --locked --extra dbt --dev` from the unpacked copy;
- verify `.env`, `.venv/`, `.git/`, `.idea/` are absent;
- scan shareable text/notebook files for real secrets from local `.env`.

## Recommended Next Steps

1. Push the repository to GitHub and add GitHub MCP/connector for issue/PR workflows.
2. Create a small task board with the agent roles above.
3. Convert the exam analysis into a final answer artifact under `docs/`.
4. If implementation is required, create `dbt/`, `dags/`, `src/`, and `tests/` with clear ownership.
5. Add automated validation scripts only after the command set stabilizes.
