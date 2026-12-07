# Coding Standards

## Structure and dependencies

- Follow the existing route → service → repository structure for new domain logic. Match nearby
  code where a route intentionally uses a repository or database session directly.
- Keep query and persistence logic in repositories and business decisions in services.
- Wire dependencies through `app/api/deps.py`; follow `get_agency_repository` and
  `get_agency_service`, with typed `Annotated[..., Depends(...)]` parameters in routes.
- Pass collaborators into services so tests can substitute them; follow `AgencyService(repo)`.
- Use [Architecture](ARCHITECTURE.md) for directory responsibilities and request flow.

## Python and shared definitions

- Follow nearby naming and import patterns; use descriptive names for domain concepts.
- Add parameter and return annotations to new functions, following existing schema and domain types.
- Define shared enums in `app/enums.py`.
- Put reusable business constants in `app/constants/` and explain non-obvious values or units.
- Extract genuinely shared logic; avoid new abstractions or dependencies for a single trivial use.

## Validation and failures

- Define request/response models in `app/schemas/`; follow the affected feature's Pydantic patterns.
- Preserve existing status codes, error details, and access checks unless the task changes them.
- Follow nearby exception handling; do not silently turn failures into successful empty results.
- Do not expose credentials or sensitive payloads in responses, exceptions, or logs.
- Follow [API Conventions](API.md) for endpoint contracts and response declarations.

## Persistence and migrations

- Write SQLAlchemy 2.x models with `Mapped[...]` and `mapped_column()`.
- Use the injected session and the affected repository's transaction pattern; do not introduce
  separate sessions or change commit boundaries without reviewing the full operation.
- The stats tables are precomputed. Rebuild them with `recompute_market_stats(session, city_id)` in
  `app/services/market_stats_service.py`.
- When changing the database schema, add an Alembic migration and review generated migrations
  before applying them.

## Tooling and verification

- Use Ruff configuration in [`pyproject.toml`](../pyproject.toml), not a duplicate style checklist.
- Follow [Testing Standards](testing-standards.md) when adding regression coverage.
- Run the commands in [AGENTS.md → Verification](../AGENTS.md#verification) and report skipped checks.
