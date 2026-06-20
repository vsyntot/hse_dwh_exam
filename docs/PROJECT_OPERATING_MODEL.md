# Project Operating Model

This document defines how the AI-agent team works on the HSE DWH exam repository. It is intentionally clear but flexible: agents should follow the process unless a task is explicitly trivial or the user asks for a different mode.

## 1. Operating Principles

| Principle | Meaning | Practical Rule |
|---|---|---|
| Outcome first | Work is judged by useful artifacts, not activity | Every task must name the expected deliverable |
| Small reversible steps | Avoid large opaque changes | Prefer small patches and validation after each meaningful unit |
| Evidence over confidence | Claims need checks | Run commands, inspect files, cite project sources |
| Security by default | `.env` and credentials are local-only | Never print, commit, package, or relay raw secrets |
| Source of truth first | Use repo docs before guessing | Read `README.md`, `AGENTS.md`, exam doc, and course notes when relevant |
| Clear ownership | Parallel work needs boundaries | Assign file/module ownership before concurrent work |
| Flexible rigor | Process should not block simple tasks | Scale the ceremony to the risk and size of the task |

## 2. Team Roles

The project uses logical agent roles. One Codex session may play multiple roles, but it must be clear which role is active for a task.

| Role | Primary Responsibility | Owns | Must Review |
|---|---|---|---|
| Product/Exam Lead | Align work with exam scoring and team goals | Requirements, task framing, acceptance criteria | Any final exam answer |
| DWH Architect | Keep warehouse design coherent | RAW/STG/DDS/MART, SCD, keys, facts, marts | Schema and ETL design |
| Data Ingestion Engineer | Build safe source-to-RAW workflows | S3, Python ingestion, batch metadata | Ingestion scripts and file contracts |
| dbt/SQL Engineer | Build transformation layer | dbt models, SQL, tests, lineage | SQL and dbt changes |
| Airflow Orchestration Engineer | Make workflows schedulable and observable | DAGs, schedules, retries, alerts | DAG/process changes |
| Data Quality/Governance Agent | Make data trustworthy | DQ tests, reconciliation, freshness, incidents | Any data-quality claim |
| Notebook/Analytics Agent | Keep notebooks executable and safe | `*.ipynb`, kernels, masked outputs | Notebook outputs before sharing |
| Release/Packaging Agent | Prepare shareable deliverables | README, requirements, archives, release checklist | Packaging and handoff |
| Security/Privacy Reviewer | Prevent leakage and unsafe access | Secrets, connectors, external tools | `.env`, MCP, DB writes, archives |

## 3. Work Item Types

Use a type label mentally or in the task tracker. The type determines default owners and validation gates.

| Type | Examples | Lead Role | Required Gate |
|---|---|---|---|
| `EXAM` | Analyze tasks, write final answers | Product/Exam Lead | Cross-check against exam doc and course notes |
| `ENV` | Dependencies, kernel, README setup | Release/Packaging Agent | `uv sync`, requirements dry-run if changed |
| `NOTEBOOK` | Connection checks, analysis notebooks | Notebook/Analytics Agent | JSON validation, kernel check, secret scan |
| `DWH-DESIGN` | Architecture, schemas, ETL design | DWH Architect | Review SCD, keys, grain, idempotency |
| `INGESTION` | S3 load scripts, batch registry | Data Ingestion Engineer | Dry-run/read-only test, row/checksum logic |
| `DBT` | dbt models, tests, docs | dbt/SQL Engineer | `dbt build` or documented limitation |
| `AIRFLOW` | DAGs, schedules, sensors | Airflow Orchestration Engineer | DAG parse/dry-run or documented limitation |
| `DQ` | Tests, reconciliation, trust model | Data Quality/Governance Agent | DQ rules mapped to risks |
| `RELEASE` | Zip, handoff, packaging | Release/Packaging Agent | Unzip test, secret scan, setup test |
| `MCP` | Connector/tool onboarding | Security/Privacy Reviewer | Scope review and explicit approval |

## 4. Work Item Lifecycle

Every non-trivial task moves through these states.

| State | Purpose | Exit Criteria |
|---|---|---|
| `Intake` | Capture what the user wants | Objective and expected artifact are clear |
| `Triage` | Classify risk and owners | Type, lead role, touched files, validation gates identified |
| `Plan` | Decide implementation path | Assumptions and steps documented for non-trivial work |
| `Execute` | Make changes or produce analysis | Files changed or answer drafted |
| `Validate` | Prove the result works | Required commands/checks run or blockers recorded |
| `Review` | Look for risks and omissions | Findings resolved or accepted |
| `Handoff` | Explain outcome clearly | Changed files, checks, risks, next steps communicated |
| `Archive` | Preserve knowledge | Durable docs updated if the task changed process/architecture |

Simple tasks may combine `Intake`, `Execute`, and `Handoff` in one short response. Risky tasks must not skip `Triage`, `Plan`, `Validate`, or `Review`.

## 5. Definition Of Ready

A task is ready for agent execution when these are known or intentionally assumed.

| Field | Required For | Notes |
|---|---|---|
| Objective | All tasks | What should be true after the work |
| Artifact | All tasks | File, notebook, archive, answer, design, script |
| Scope boundary | Non-trivial tasks | What not to touch |
| Source material | EXAM, DWH-DESIGN, DQ | Exam doc, course notes, existing README/docs |
| Environment | ENV, NOTEBOOK, DBT, AIRFLOW | Python, uv, Docker, local services, credentials presence |
| Risk level | All tasks | Low, medium, high |
| Validation gate | All tasks | Commands or review method |
| Owner | Multi-agent tasks | Lead role and file ownership |

If a required field is missing, the lead agent should either ask a targeted question or state a safe assumption and continue.

## 6. Definition Of Done

A task is done when the relevant items are satisfied.

| Area | Done Means |
|---|---|
| User outcome | The requested artifact or answer exists |
| Reproducibility | Setup or execution instructions are updated if behavior changed |
| Validation | Required checks passed or limitations are explicit |
| Security | Shareable files contain no real secrets |
| Ownership | Changed files are named in the handoff |
| Knowledge | Durable docs are updated when decisions/processes changed |
| Packaging | If delivery is an archive, it was unpacked and smoke-tested |

## 7. Standard Process Cards

### 7.1 Intake And Triage

Trigger: every user request that is more than a one-line answer.

Lead: role depends on type.

Inputs:

- user request;
- current repo state;
- relevant docs.

Steps:

1. Restate the objective in operational terms.
2. Identify type: `EXAM`, `ENV`, `NOTEBOOK`, `DWH-DESIGN`, `INGESTION`, `DBT`, `AIRFLOW`, `DQ`, `RELEASE`, or `MCP`.
3. Identify touched files or directories.
4. Identify risk level.
5. Identify validation gate.
6. Start execution if assumptions are safe.

Output:

- short user update;
- plan if the task is substantial;
- no file changes yet unless the task is simple and safe.

Escalate when:

- the request implies destructive DB operations;
- credentials or real data may be exposed;
- acceptance criteria are ambiguous and unsafe to assume;
- external MCP/tool access is required.

### 7.2 Discovery

Trigger: the agent lacks enough context to make a safe change.

Lead: role assigned by work type.

Steps:

1. Read the smallest sufficient set of files.
2. Prefer project docs over general knowledge.
3. Use `rg`/`find` for fast search.
4. Summarize findings before editing if the task is large.
5. Stop discovery when there is enough context to act.

Output:

- concise context summary;
- decision about files to edit;
- validation plan.

Anti-patterns:

- reading every file when a targeted search is enough;
- using `.env` values as documentation;
- inventing architecture not grounded in course terms or project files.

### 7.3 Planning

Trigger: task touches more than one file, changes architecture/process, or may be risky.

Steps:

1. Define the target artifact.
2. List concrete edits.
3. Define validation commands.
4. Name assumptions.
5. Name rollback-safe boundaries.

Output:

- a short plan in the user update or task doc;
- one active step at a time when using a plan tracker.

Flex rule:

- Skip formal planning for docs typo fixes, small README edits, and simple command outputs.

### 7.4 Implementation

Trigger: plan is clear enough to act.

Steps:

1. Edit only owned files.
2. Preserve existing user changes.
3. Use `apply_patch` for small deterministic edits.
4. Use scripts only when generating or transforming larger artifacts.
5. Keep generated files reproducible.
6. Update docs when commands or behavior change.

Output:

- changed files;
- no unrelated rewrites;
- no hidden local-only dependencies.

Escalate when:

- unexpected file changes appear;
- validation requires external write access;
- a dependency change would invalidate lock/requirements consistency.

### 7.5 Validation

Trigger: after implementation or before handoff.

Default gates by type:

| Type | Commands/Checks |
|---|---|
| Docs-only | secret scan, link/path sanity, `git status --short` |
| ENV | `uv sync --locked --extra dbt --dev`, requirements dry-run if changed |
| NOTEBOOK | `python3 -m json.tool`, kernel metadata check, optional `nbconvert --execute`, secret scan |
| DWH-DESIGN | manual design review for grain, keys, SCD, idempotency, DQ |
| DBT | `dbt parse`, `dbt build`, `dbt test` where available |
| AIRFLOW | DAG import/parse, schedule/data interval review |
| RELEASE | zip test, unzip test, forbidden-file scan, setup smoke-test |
| MCP | scope review, read-only preference, user approval |

If a check cannot be run, document why and state the residual risk.

### 7.6 Review

Trigger: before final answer for non-trivial work.

Review questions:

- Does the result solve the user request?
- Did we change only intended files?
- Are secrets excluded and masked?
- Are setup instructions still true?
- Are validation results recorded?
- Are there hidden assumptions that need to be surfaced?
- Would another team member be able to continue from the handoff?

Output:

- corrected artifact or documented residual risk.

### 7.7 Handoff

Trigger: final response or agent-to-agent transfer.

Required content:

- solution summary;
- changed files;
- validation performed;
- residual risks or blockers;
- next recommended action if useful.

For agent-to-agent handoff, include:

- current state;
- file ownership already touched;
- commands already run;
- assumptions not yet verified.

### 7.8 Knowledge Update

Trigger: a decision or process should persist beyond one task.

Where to update:

| Knowledge | File |
|---|---|
| Setup and handoff | `README.md` |
| Agent behavior | `AGENTS.md` |
| Roles/tools/skills | `docs/AI_AGENT_OPERATING_MODEL.md` |
| Daily process | `docs/PROJECT_OPERATING_MODEL.md` |
| DWH design decisions | `docs/architecture/` when created |
| Exam answer artifacts | `docs/` or dedicated answer notebook |

Rule:

- Do not bury durable decisions only in chat.

### 7.9 Release And Packaging

Trigger: user asks to share, archive, submit, or hand off.

Lead: Release/Packaging Agent.

Steps:

1. Check `git status --short`.
2. Validate notebooks and compose config.
3. Run environment sync if dependency files changed.
4. Stage files into a temporary package directory.
5. Exclude `.env`, `.venv/`, `.git/`, `.idea/`, caches, local exports.
6. Create archive outside the project folder.
7. Test archive with `zip -T`.
8. Unpack into `/tmp` and run setup smoke-test.
9. Scan shareable files for real secrets.
10. Report archive path and exact contents policy.

Output:

- archive path;
- test results;
- excluded sensitive files.

### 7.10 MCP And External Tool Onboarding

Trigger: a task would benefit from GitHub, Drive, Slack, Teams, Notion, Linear, DB, S3, or another external connector.

Lead: Security/Privacy Reviewer.

Steps:

1. Confirm the connector solves a concrete task.
2. Prefer existing local files or official APIs before adding broad access.
3. Define minimum scope.
4. Prefer read-only permissions first.
5. Document why the connector is needed.
6. Get explicit user approval before installing or relying on the connector.
7. Never pass `.env` secrets into connector messages or documents.

Output:

- connector decision;
- scope and risk note;
- update to `docs/AI_AGENT_OPERATING_MODEL.md` if the tool becomes regular.

## 8. Risk Levels

| Level | Examples | Required Controls |
|---|---|---|
| Low | Docs edit, README clarification, local read-only command | Basic validation and final summary |
| Medium | Notebook changes, dependency export, packaging, Docker config | Secret scan, reproducibility check, affected-file review |
| High | DB writes, S3 writes, Airflow deployment, credential handling, MCP install | Explicit user approval, rollback plan, Security/Privacy review |

High-risk work must not be hidden inside a broad task. It needs a separate explicit decision.

## 9. Cadence

This project does not need heavyweight ceremonies. Use asynchronous checkpoints.

| Cadence | Purpose | Output |
|---|---|---|
| Per task | Clarify and complete the requested work | Handoff summary |
| Per milestone | Align next chunk of work | Updated checklist or GitHub issues |
| Before sharing | Verify repo is clean and safe | Archive/release validation notes |
| After incident | Learn and prevent recurrence | Short note in docs or issue |

Suggested milestones:

1. Environment and packaging ready.
2. Exam task analysis ready.
3. Final exam answer ready.
4. Optional DWH implementation scaffold ready.
5. Optional dbt/Airflow implementation ready.

## 10. Decision Records

Use lightweight ADRs only for decisions that will matter later.

Recommended path when needed:

```text
docs/architecture/ADR-0001-short-title.md
```

ADR template:

```markdown
# ADR-0001: Short Title

## Context

What decision is needed and why.

## Decision

What we chose.

## Consequences

What becomes easier, harder, or constrained.

## Validation

How we know this decision works.
```

Use ADRs for:

- choosing SCD strategy;
- adding a new source;
- changing orchestration approach;
- introducing MCP connectors;
- changing packaging or security policy.

## 11. Communication Rules

User-facing updates should be concise and factual.

Good update shape:

```text
I found X. I will change Y and validate with Z.
```

Final answer shape:

```text
Changed: files.
Validated: commands and results.
Risk: remaining issue or none.
Next: optional recommendation.
```

Avoid:

- vague progress claims;
- hiding failed checks;
- long explanations when a command result is enough;
- exposing raw credential values.

## 12. Process Flexibility

The operating model is flexible by design.

Use the full process when:

- more than one file changes;
- an external service is involved;
- a notebook or archive is shared;
- data correctness, DWH architecture, or credentials are affected;
- multiple agents work at once.

Use a lightweight process when:

- the task is a small docs edit;
- the user asks a direct question;
- no files are changed;
- validation is obvious and low risk.

Do not use process as a reason to slow down safe work. Do use process to prevent irreversible or hard-to-debug mistakes.
