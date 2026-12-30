# Agent setup

A minimal [AGENTS.md](https://agents.md) starter for frontend, backend, script, and infrastructure repositories, usable with Claude Code, Codex, and other coding agents.

## Global setup — once per user

- Merge [global/AGENTS.md](global/AGENTS.md) into `~/.claude/CLAUDE.md` (Claude Code) or `~/.codex/AGENTS.md` (Codex; `$CODEX_HOME/AGENTS.md` if configured).
- `global/` contains templates, not automatically loaded configuration. Preserve existing rules.

## Project setup — per repository

- Copy `AGENTS.md` and `docs/` from [templates/](templates/); fill in project details and check commands. Keep coding conventions in `docs/CODING-STANDARDS.md` and omit inapplicable guidance.
- Claude Code 2.1.277+ reads `AGENTS.md` natively by default when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in the working directory or above. Also copy [templates/CLAUDE.md](templates/CLAUDE.md), which imports `AGENTS.md`, for older versions or alongside `CLAUDE.local.md`. Other tools must load `AGENTS.md` through their supported mechanism.
- In Claude Code, check what loaded with `/context all`, and audit instructions with `/doctor prompt-audit` (2.1.283+).
- Merge `.gitignore` entries and existing instructions rather than overwriting them.
- Keep credentials and personal configuration out of the shared setup.

## Worked example

See [examples/darindex-api/](examples/darindex-api/README.md) for the actual `darindex-api` agent guide and topic docs, copied without rewriting. Verified documentation issues are fixed in the source project before refreshing the example. This is a documentation-only snapshot, not a runnable application or configuration for this repository.

## Optional installations

- Anthropic [frontend-design skill](global/README.md#frontend-design-skill): visual-design guidance for frontend work; complements framework-specific agents.

- [Subagents](global/README.md#subagents): optional role definitions for delegation.

- Claude Code [hooks](global/hooks/README.md): final lint checks and desktop notifications. Merge [settings.json](global/settings.json) into your global settings; do not overwrite existing configuration.

- [GitHub MCP](global/README.md#github-mcp): reusable server configuration with an environment-variable placeholder for authentication.

## Optional features

### Worktrees

- If your workflow allows separate branches, commit shared instructions first, then launch an isolated checkout:

```bash
claude --worktree feature-name
```

- Initialize dependencies and local configuration separately. Worktrees isolate files, not services or databases.
- Review and merge separately; preserve changes and ignored files before cleanup.
- [Claude Code worktree documentation](https://code.claude.com/docs/en/worktrees).
