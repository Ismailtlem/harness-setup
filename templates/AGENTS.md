# Project Agent Guide

- Describe the project's purpose, main capabilities, stack, and important constraints.

## Configuration and Safety

- Define configuration, ignore rules, secrets handling, and actions requiring approval.
- Never expose credentials, bypass permissions, or discard unrelated work.

## Topic Docs

| Task                                                                        | Read before starting                           |
|-----------------------------------------------------------------------------|------------------------------------------------|
| Add or change implementation code, scripts, or infrastructure configuration | [Coding Standards](docs/CODING-STANDARDS.md)   |
| Add modules, change components, or decide where code belongs                | [Architecture](docs/ARCHITECTURE.md)           |
| Add or change public interfaces, endpoints, or command contracts            | [API and Interface Conventions](docs/API.md)   |
| Add or change tests                                                         | [Testing Standards](docs/testing-standards.md) |

## Verification

- Add this repository's check commands and where to run them:
  - Tests: Not configured.
  - Lint/type checks: Not configured.
  - Build/validation: Not configured.
- A task is done when the requested behavior works, applicable checks pass, and the diff has been reviewed.
- Report changes, check results, skipped checks, and remaining gaps.
