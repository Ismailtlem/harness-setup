# Catalog API Coding Standards

## Project conventions

- Use Python 3.12 and the dependencies declared in the target application's `pyproject.toml`; manage the environment with uv.
- Follow nearby names and imports. Use `snake_case` for modules/functions and `PascalCase` for classes; keep annotations on public functions and injected collaborators.
- Treat the application's Ruff configuration as the source of truth for automated style rules. Do not invent a separate formatter or type-checker gate.
- Follow the boundaries in [Architecture](ARCHITECTURE.md). Extend an existing service or repository before adding a generic abstraction.

## Implementation

- Use typed `Annotated[..., Depends(...)]` dependencies in routes; construct services and repositories in `app/api/deps.py`.
- Inject collaborators through service constructors. Keep framework dependency resolution out of business logic so unit tests can instantiate services directly.
- Use Pydantic v2 models for request validation and response serialization. Keep database mappings separate; use SQLAlchemy 2.x `Mapped[...]` and `mapped_column()` patterns in persistence models.
- Use the existing synchronous or asynchronous session pattern consistently. Do not put blocking database or network calls directly in an async handler.
- Let repositories handle queries and flushes while the request session lifecycle owns commit, rollback, and cleanup. Do not create a second transaction policy in a route.
- Translate expected domain failures at the HTTP boundary; do not hide unexpected exceptions with a success response or expose internal exception details to clients.
- Read settings through `app/core/` and inject external clients. Never hard-code credentials or add live network access as an import-time side effect.
- When changing a persisted model, review whether an Alembic migration is required. Do not rewrite an applied migration or run it against a shared database without authorization.

## Verification

Add regression coverage following [Testing Standards](testing-standards.md), and run the commands in [AGENTS.md → Verification](../AGENTS.md#verification). Keep API changes consistent with [API conventions](API.md).
