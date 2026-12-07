# FastAPI backend example

A filled-in agent setup for a fictional catalog API, inspired by `darindex-api`. It shows how to turn the root starter into concrete, task-oriented project guidance without copying credentials, deployment details, or business logic.

This directory contains documentation only, not a runnable application. Paths, commands, and conventions below describe the **target backend**, not `harness-setup`. The assumed stack is Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.x, PostgreSQL, Alembic, uv, pytest/httpx, and Ruff.

## Use it in an existing backend

1. Compare the assumed structure in [Architecture](docs/ARCHITECTURE.md) with the actual application.
2. Merge `AGENTS.md` and `docs/` into the backend, replacing paths, commands, and conventions with verified project facts. Do not overwrite existing instructions.
3. For Claude Code, merge the `@AGENTS.md` import from `CLAUDE.md` into the backend's root `CLAUDE.md`. Other agents should load `AGENTS.md` through their supported mechanism.
4. Merge the root starter's [ignore entries](../../.gitignore); keep credentials and personal configuration local.
5. Run the backend's checks and correct any guidance that does not match its behavior.

Global installation remains separate: follow the root [setup instructions](../../README.md#global-setup--once-per-user). This example does not install hooks, skills, MCP servers, or tool permissions.

## What the example demonstrates

- [AGENTS.md](AGENTS.md): purpose, safety, task-based documentation links, concrete verification commands, and completion criteria.
- [Architecture](docs/ARCHITECTURE.md): directory responsibilities, request flow, and transaction ownership.
- [Coding Standards](docs/CODING-STANDARDS.md): Python and dependency-injection patterns without duplicating linter configuration.
- [API conventions](docs/API.md): schema definitions, route registration, access controls, and compatibility.
- [Testing Standards](docs/testing-standards.md): route and service test patterns, dependency cleanup, and integration-test limits.

The narrow catalog domain is illustrative. Authentication, pagination, and transaction behavior must be checked against the application before adopting these rules.
