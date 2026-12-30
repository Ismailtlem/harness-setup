## Darindex API Agent Guide

Darindex API is a FastAPI API for Moroccan real-estate data, estimation, market analytics,
recommendations, leads, agencies, and inbox messages. It uses Python 3.12, Pydantic v2,
SQLAlchemy 2.x, PostgreSQL for monthly analytics, Alembic, and `uv`.

## Configuration and Safety

- Honor `.ignore` during routine file discovery and search. Inspect an ignored path explicitly only
  when the task requires it.

## Topic Docs

| Task                                                                 | Required reading before starting               |
|----------------------------------------------------------------------|------------------------------------------------|
| Add files or modules, change layers, or determine where code belongs | [Architecture](docs/ARCHITECTURE.md)           |
| Apply implementation conventions or coding standards                 | [Coding Standards](docs/CODING-STANDARDS.md)   |
| Add or edit endpoints                                                | [API Design Patterns](docs/API.md)             |
| Add or edit tests                                                    | [Testing Standards](docs/testing-standards.md) |

## Verification

This section is the source of truth for core verification commands. Run them from the
repository root:

- Tests: `uv run pytest tests/`
- Diff hygiene: `git diff --check`


## At session start
- Read only task-relevant topics in DECISIONS.md.
- Follow Verification for code changes.

## Definition of Done

- The requested behavior works and the relevant checks pass.
- Report what was verified, the commands run, and their results.

## At the end of every task
- Update DECISIONS.md only for new/changed non-obvious choices: decision + reason, not code descriptions or process rules.

## Persistent Memory

- Save durable project knowledge in auto-memory.
- Keep MEMORY.md concise and use topic-specific files.
- Do not duplicate existing project documentation.
