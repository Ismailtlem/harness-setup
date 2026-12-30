# Testing Standards

## Organization

- Use pytest, `test_<feature>.py` files, and `test_<behavior>` functions.
- Place tests in the existing layer folders under `tests/`.
- Follow a nearby test rather than creating a new layout.
- Keep app/MCP tests at the root of `tests/` (`tests/test_main.py` and `tests/test_mcp_server.py`).

## API route pattern

- Reuse `client`, payload, result, and fake-service fixtures from
  [`tests/conftest.py`](../tests/conftest.py).
- Override the route's service dependency, then make a request.
- Assert status, relevant JSON, and service arguments.
- Follow this example from [test_estimation.py](../tests/api/routes/test_estimation.py):

```python
from app.api import deps
from app.schemas.estimation import PriceEstimationRequest
from main import app


def test_price_estimation_forwards_optional_fields(
    client, detailed_estimation_payload, fake_estimation_result, fake_estimation_service,
):
    app.dependency_overrides[deps.get_estimation_service] = lambda: fake_estimation_service
    response = client.post("/price-estimation", json=detailed_estimation_payload)
    assert response.status_code == 200
    assert response.json() == fake_estimation_result
    fake_estimation_service.estimate.assert_called_once_with(
        PriceEstimationRequest(**detailed_estimation_payload)
    )
```

- Use the shared client fixture's override cleanup instead of repeating it.
- Do not construct a separate client in each route test.
- Share reusable fixtures; keep module-specific fixtures local.
- Cover relevant validation and service-error cases.
- Assert the error response and whether the service should have been called.

## Unit test pattern

- Instantiate the class under test with mocked collaborators.
- Call the method and assert its result and relevant collaborator arguments.
- Follow [test_agency_service.py](../tests/services/test_agency_service.py) for services.
- Follow [test_city_repository.py](../tests/repositories/test_city_repository.py) for repositories.
- Use parametrization when testing the same behavior with several inputs.

## Isolation and verification

- Reuse shared setup and cleanup fixtures from `tests/conftest.py`.
- Mock dependencies for isolated tests; use disposable, non-production resources for integrations.
- Run the test command listed in [AGENTS.md → Verification](../AGENTS.md#verification).
- Report commands, results, and skipped checks honestly.
