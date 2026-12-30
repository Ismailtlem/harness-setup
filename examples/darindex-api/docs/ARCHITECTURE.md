# Darindex API Architecture


## Code Structure

- `main.py`: FastAPI application and global middleware/error handling.
- `app/api/routes/`: HTTP endpoints; register routers in `app/api/main.py`.
- `app/api/deps.py`: FastAPI dependency factories and authentication dependencies.
- `app/services/`: business logic.
- `app/repositories/`: SQLAlchemy queries and persistence.
- `app/models/`: SQLAlchemy ORM models.
- `app/schemas/`: Pydantic request and response models.
- `app/constants/` and `app/enums.py`: shared business constants and enums.
- `alembic/versions/`: database migrations.
- `scripts/`: data import.

## Implementation Conventions

See [Coding Standards](CODING-STANDARDS.md).

## Request Flow and Database Access

- Default flow for new domain logic: route → service → repository → database.
- Routes use the models in `app/schemas/` for request and response validation where declared.
  Keep new business logic in services and query/persistence logic in repositories.
- Existing exceptions include direct repository access in `stats.py`, session access in
  `admin.py`, aggregation in `market_data.py`, and direct session queries in
  `app/services/market_stats_service.py`. Follow the affected feature's existing pattern;
  do not assume every request traverses all layers.
