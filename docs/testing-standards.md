# Testing Standards

## Organization

- Use the project's existing test framework, naming conventions, and directory layout.
- Follow a nearby test for the same kind of behavior rather than introducing a new pattern.
- Share reusable fixtures and helpers; keep test-specific setup local.

## Behavior test pattern

- Reuse existing test clients, fixtures, temporary resources, and dependency fakes.
- Arrange dependencies, exercise the behavior, then assert the relevant result or observable effect.
- For a UI, check user interactions and rendered output; for an API, check responses and relevant dependency arguments.
- For scripts, check exit codes, output, and filesystem effects; for infrastructure, follow existing validation or plan checks without applying live changes.
- Cover relevant validation, access controls, and failure cases.
- Reuse shared setup and cleanup instead of repeating them in each test.

## Unit test pattern

- Create the component under test with controlled dependencies.
- Exercise one behavior and assert its result or observable effects.
- Use mocks or fakes where isolation is needed, following existing tests.
- Use parameterized or table-driven tests for the same behavior with multiple inputs.

## Isolation and verification

- Reuse shared configuration, setup, and cleanup helpers.
- Mock dependencies for isolated tests; use disposable, non-production resources for integrations.
- Run the test command listed in [AGENTS.md → Verification](../AGENTS.md#verification).
- Report commands, results, and skipped checks honestly.
