# Catalog API Agent Guide

## Purpose and stack

A backend for managing catalog items through a JSON HTTP API. The target application uses Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.x, PostgreSQL, Alembic, and uv. Tests use pytest/httpx; Ruff provides lint checks.

## Configuration and safety

- Load configuration through `app/core/`; keep secrets in local environment variables or ignored `.env` files. Share only sanitized `.env.example` values.
- Never expose credentials, bypass permissions, or discard unrelated work. Do not copy production data into tests or logs.
- Ask before applying migrations, modifying live data, deploying, or publishing unless explicitly authorized for that action. Creating a migration does not authorize applying it.
- Follow the installed global work rules. Commit and push only when explicitly authorized; verification alone does not authorize publication.

## Topic docs

Read only the guidance relevant to the task, then inspect nearby implementation and tests.

| Task | Read before starting |
|------|----------------------|
| Add or change Python implementation | [Coding Standards](docs/CODING-STANDARDS.md) |
| Add modules, change dependencies, or place new code | [Architecture](docs/ARCHITECTURE.md) |
| Add or change routes, schemas, or public behavior | [API and Interface Conventions](docs/API.md) |
| Add or change tests | [Testing Standards](docs/testing-standards.md) |

## Verification

Run from the target backend's repository root, with dependencies installed using `uv sync`:

```bash
uv run pytest tests/
uv run ruff check app/ tests/ main.py
git diff --check
```

- Run focused tests during development, then the suite before handoff.
- No separate type-check or build command is defined for this example. Do not claim those checks ran.
- Isolated tests must not connect to a real database or external provider. Passing them does not verify migrations or PostgreSQL-specific behavior; use a disposable database for relevant integration checks.
- Report command results, failures, and skipped or blocked checks. Do not substitute startup for verification.

## At session start

- Read this guide and applicable nested instructions; confirm the task, checkout, and existing changes before editing.
- Consult the topic docs above and the closest route, service, repository, and tests for the behavior being changed.
- If present, read `PROGRESS.md` for current blockers and next steps; do not load unrelated project history.

## Definition of done

- The requested behavior works, relevant tests and lint pass, and the diff has been reviewed.
- Changed routes and schemas agree with router registration and generated OpenAPI.
- No credentials, unrelated edits, or temporary artifacts are included.
- State any checks or behaviors that remain unverified. Publishing is required only when requested.

## At the end of every task

- Report changes, verification results, blockers, and remaining work concisely.
- If the project uses `PROGRESS.md`, keep only current state, verification, blockers, and next steps, not a running history.
- Update `DECISIONS.md` only for changed, non-obvious choices and their reasons. These files are optional; do not create them for routine work.
- Remove files created solely for temporary use.

## Persistent memory

Use existing project documentation for shared decisions and the harness's persistent memory for durable, non-obvious context when available. Do not store credentials, duplicate code or documented rules, or save a task transcript.
