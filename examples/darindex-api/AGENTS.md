## Darindex API Agent Guide

FastAPI API for Moroccan real-estate data, estimation and market analytics.

## Configuration and Safety

- Honor `.ignore` during search; open ignored paths only when the task requires it.
- Keep `.env.example` sanitized and in step with new variables.
- Ask before applying migrations or running data scripts against a non-disposable database, and
  before deploying.

## Topic Docs

| Task                                  | Read before starting                           |
|---------------------------------------|------------------------------------------------|
| Change code, scripts or configuration | [Coding Standards](docs/CODING-STANDARDS.md)   |
| Add modules or change layers          | [Architecture](docs/ARCHITECTURE.md)           |
| Change endpoints or MCP tools         | [API Conventions](docs/API.md)                 |
| Change tests                          | [Testing Standards](docs/testing-standards.md) |

## Verification

Run from the repository root:

- Tests: `uv run pytest tests/`
- Lint: `uv run ruff check .`
- Diff hygiene: `git diff HEAD --check`

Done means the behavior works and these pass; report the results and anything skipped.
