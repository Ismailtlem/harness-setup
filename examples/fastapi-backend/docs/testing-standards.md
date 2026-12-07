# Catalog API Testing Standards

## Organization

```text
tests/
  conftest.py              # Safe settings, shared clients, dependency cleanup
  api/routes/              # HTTP behavior with injected services
  services/                # Use cases with fake repositories or clients
  repositories/            # Query behavior; real SQL needs a disposable database
  schemas/                 # Validation and serialization
```

Use pytest and the existing httpx/FastAPI client fixtures. Keep reusable setup in `tests/conftest.py`; follow a nearby test before introducing a new client or mock pattern.

## Route test pattern

For the illustrative item lookup:

1. Override the service dependency from `app/api/deps.py` with a fake returning a known item.
2. Call `GET /items/{item_id}` with the shared client.
3. Assert the status and response fields, and verify that the fake received the requested ID.
4. Add a missing-item case and invalid-input case. Where access controls apply, test denied access as well as allowed access.

Use fixture teardown, including on failure, to restore dependency overrides and close clients. Preserve any overrides installed by the fixture's caller rather than clearing unrelated setup.

## Service and repository test patterns

- Instantiate the service with a fake repository, exercise one use case, and assert the result plus relevant collaborator arguments or effects.
- Cover expected failures and confirm that invalid input does not trigger a write or external call.
- Use parameterized tests for the same behavior with multiple inputs.
- Mocked session tests can check query construction or collaborator calls, but cannot prove SQL validity, constraints, or transaction behavior. Test those against disposable PostgreSQL resources when relevant.

## Isolation and verification

- Supply dummy settings before application imports. Isolated tests must block unintended SQLAlchemy connections and replace external clients; a missing override must not fall through to a real service.
- Keep integration checks separate from the isolated suite and explicitly configure a disposable database. Never infer that an environment variable points to a safe database; verify the target before migrations or writes.
- Test migration and PostgreSQL-specific behavior against that database when the task changes it. Passing isolated tests is not evidence that migrations work.
- Run the commands in [AGENTS.md → Verification](../AGENTS.md#verification). Report failures and skipped integration checks; do not claim a type-check, build, or live database check that did not run.
