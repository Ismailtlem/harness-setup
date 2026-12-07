# Catalog API Architecture

This is the assumed target backend layout, not files supplied by this documentation example.

## Code structure

```text
main.py                    # Application entry point
app/
  api/
    main.py                # Router registration
    deps.py                # Session and service dependency factories
    routes/items.py        # Catalog HTTP routes
  core/                    # Settings and shared infrastructure configuration
  models/                  # SQLAlchemy persistence models
  schemas/                 # Pydantic request and response models
  repositories/            # Database queries and persistence operations
  services/                # Catalog use cases and business decisions
alembic/versions/          # Database migrations
tests/                     # See Testing Standards for organization
```

- Routes translate HTTP input and results; they do not issue SQL or own business rules.
- Services coordinate use cases and receive repositories or other collaborators through their constructors. They do not depend on FastAPI request objects.
- Repositories encapsulate SQLAlchemy queries and receive a session; they do not construct HTTP responses.
- `app/api/deps.py` wires the session, repositories, and services. Keep dependencies flowing from routes to services to repositories, not in reverse.
- Request and response schemas belong in `app/schemas/`; persistence mappings belong in `app/models/`. Neither should contain route handlers.

## Request flow

For an illustrative `GET /items/{item_id}`:

1. Router registration in `app/api/main.py` exposes the route from `app/api/routes/items.py`.
2. FastAPI validates path input and resolves the service dependency from `app/api/deps.py`.
3. The service asks its repository for the item and returns a result or signals that it is absent.
4. The route maps absence to HTTP 404 and serializes a successful result through its response schema.

For writes, the request-scoped session dependency owns the transaction: commit after successful use-case execution, roll back on failure, and always close the session. Repositories may flush but must not commit independently. Keep this policy consistent with the actual application's existing session lifecycle before adopting the example.

Configuration belongs in `app/core/`. Inject external clients so tests can substitute fakes rather than requiring credentials or live services. Keep implementation details in [Coding Standards](CODING-STANDARDS.md) and HTTP behavior in [API conventions](API.md).
