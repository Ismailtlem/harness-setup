# API Conventions

## Source of truth

Use `/openapi.json` for documented HTTP operations and schemas; hidden routes and
non-OpenAPI interfaces are not included. Check application and router registration
before documenting an endpoint: a route file alone does not establish that it is
exposed. Keep this guide focused on conventions, not a second endpoint catalog.

## Route definition

- Register domain routers in `app/api/main.py`; define handlers in
  `app/api/routes/<domain>.py`.
- Define request validation and JSON response schemas in `app/schemas/`.
- For new JSON endpoints, declare `response_model` and a matching return annotation.
  Use the appropriate response type for streaming or file downloads.
- Keep handlers focused on HTTP concerns and delegate application logic to services.
- Read the actual route and dependencies for access rules, pagination, and failure
  behavior; do not assume these are uniform across endpoints.

## Contract changes

Preserve existing paths, inputs, outputs, and behavior unless the task explicitly
changes them. Update the relevant schemas and route metadata together, and test
changed behavior using [Testing Standards](testing-standards.md).
Document only verified, currently exposed interfaces; avoid speculative examples.
