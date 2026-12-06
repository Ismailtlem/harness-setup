# API and Interface Conventions

## Source of truth

- Identify the authoritative public contract, such as OpenAPI, exported types, CLI help, or module inputs and outputs.
- Verify which interfaces are actually exposed; generated documentation may be incomplete.
- Keep this guide focused on conventions, not a second interface catalog. If no public interface exists, state that here.

## Interface definition

- Document where interfaces and their inputs and outputs are defined, following existing project patterns.
- Describe relevant validation, access controls, results, errors, and compatibility requirements.
- For HTTP APIs, include route registration and request/response schemas; do not assume uniform authentication, pagination, or errors.

## Contract changes

- Preserve existing inputs, outputs, and behavior unless the task explicitly changes them.
- Update contract definitions and their documentation together; verify changed behavior using [Testing Standards](testing-standards.md).
- Document only verified interfaces and conventions.
