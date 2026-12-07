# Catalog API and Interface Conventions

## Source of truth

- Inspect route decorators in `app/api/routes/`, registration in `app/api/main.py`, and Pydantic models in `app/schemas/` together. A route module is not exposed until registered.
- Check the running application's generated OpenAPI at `/openapi.json` for documented contracts. Also inspect route code for behavior or routes excluded from the schema.
- This guide describes conventions, not a second endpoint catalog. The catalog paths below are illustrative and must be adapted to the target application.

## Routes and schemas

- Keep route handlers thin: validate transport input, call the injected service, and map results to the declared response schema.
- Declare request and response models explicitly. Do not return an ORM object's internal dictionary or expose persistence-only fields.
- For an illustrative `GET /items/{item_id}`, return the item schema on success and HTTP 404 when the service reports no item. Invalid path or request data uses FastAPI's validation response unless a documented handler overrides it.
- Keep expected not-found or conflict failures distinct from unexpected server errors. Do not return database exception messages, credentials, or stack traces to clients.
- Inspect authentication and authorization dependencies on the route and parent routers before changing access. Do not assume every endpoint has the same access policy or remove an existing check for convenience.
- Reuse the target application's pagination and error conventions where they exist; do not introduce a second envelope or silently change defaults.

## Contract changes

Preserve existing paths, field names, status codes, defaults, and access controls unless the task explicitly changes them. Update route registration, schemas, and relevant documentation together, then cover success, validation, access controls where applicable, and expected failures using [Testing Standards](testing-standards.md).
