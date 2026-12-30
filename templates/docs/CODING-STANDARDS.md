# Coding Standards

## Project conventions

- Record project-specific naming, file organization, and language conventions here; omit anything that does not apply.
- Follow nearby code and existing patterns before introducing a new abstraction or dependency.
- Follow the component boundaries described in [Architecture](ARCHITECTURE.md).

## Implementation

- Use clear names and small, focused components, functions, or scripts.
- Reuse shared logic and configuration; keep task-specific details local.
- Follow existing validation and error-handling patterns; make failures visible.
- Keep secrets out of code and avoid unintended filesystem, network, or infrastructure changes.
- Preserve existing behavior and public contracts unless the task changes them.

## Tooling and checks

- Use the repository's formatter, linter, and type-checker configuration as the source of truth; do not duplicate their rules here.
- Follow [Testing Standards](testing-standards.md) and use the commands in [AGENTS.md → Verification](../AGENTS.md#verification).
