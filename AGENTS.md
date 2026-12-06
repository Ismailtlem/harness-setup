# Project Agent Guide

- Describe the project's purpose, main capabilities, stack, and important constraints.

## Configuration and Safety

- Define configuration, ignore rules, secrets handling, and actions requiring approval.
- Never expose credentials, bypass permissions, or discard unrelated work.

## Topic Docs

- Link documentation by task so agents read only the guidance they need.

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
- Run applicable checks after changes; report results and skipped checks.

## Work Rules

- Follow the global work rules configured for your harness.
- For Claude Code, these are in `~/.claude/rules/work-rules.md`.
- Add only repository-specific workflow rules here.

## At session start

- Specify what context to read and how to identify the current task before editing.
- Read applicable AGENTS.md files, relevant docs, and current progress notes if used.
- Confirm the task scope and active checkout; avoid loading unrelated project history.

## Definition of Done

- State the evidence required to consider a task complete.
- The requested behavior works, relevant checks pass, and the diff has been reviewed.
- Report changes, verification results, and remaining gaps.
- Publishing is not required unless requested; identify blocked or unverified work clearly.

## At the end of every task

- Define how to hand off work and maintain project continuity without keeping a log.
- If used, update PROGRESS.md with current state, verification, blockers, and next steps.
- Update DECISIONS.md only for changed, non-obvious choices and their reasons.
- Remove temporary files you created and keep the handoff concise.

## Persistent Memory

- Explain where durable knowledge belongs and what should not be saved.
- Use the harness's persistent memory if available, or existing project documentation.
- Keep notes concise; do not duplicate code, documented rules, or task history.
