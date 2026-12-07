# Agent setup

A minimal [AGENTS.md](https://agents.md) starter for frontend, backend, script, and infrastructure repositories, usable with Claude Code, Codex, and other coding agents.

## Global setup — once per user

- Merge [global/AGENTS.md](global/AGENTS.md) into `~/.claude/CLAUDE.md` (Claude Code) or `~/.codex/AGENTS.md` (Codex; `$CODEX_HOME/AGENTS.md` if configured).
- Install [work-rules.md](global/rules/work-rules.md) at `~/.claude/rules/work-rules.md`; for other tools, merge it into their global instructions.
- `global/` contains templates, not automatically loaded configuration. Preserve existing rules.

## Project setup — per repository

- Copy `AGENTS.md` and `docs/`; fill in project details and check commands. Keep coding conventions in `docs/CODING-STANDARDS.md` and omit inapplicable guidance.
- For Claude Code, also copy `CLAUDE.md`, which imports `AGENTS.md`. Other tools must load `AGENTS.md` through their supported mechanism.
- Merge `.gitignore` entries and existing instructions rather than overwriting them.
- Keep credentials and personal configuration out of the shared setup.

## Worked example

See [examples/darindex-api/](examples/darindex-api/README.md) for the actual `darindex-api` agent guide and topic docs, copied without rewriting. Verified documentation issues are fixed in the source project before refreshing the example. This is a documentation-only snapshot, not a runnable application or configuration for this repository.

## Optional installations

- Anthropic [frontend-design skill](global/README.md#frontend-design-skill): visual-design guidance for frontend work; complements framework-specific agents.

- Claude Code [hooks](global/hooks/README.md): final lint checks and desktop notifications. Merge [settings.json](global/settings.json) into your global settings; do not overwrite existing configuration.

- [GitHub MCP](global/README.md#github-mcp): reusable server configuration with an environment-variable placeholder for authentication.
- Claude Code `/code-review` skill: reviews repository standards and task-prompt requirements. Install separately at `~/.claude/skills/code-review/SKILL.md`; not included here.

## Optional features

### Worktrees

- If your workflow allows separate branches, commit shared instructions first, then launch an isolated checkout:

```bash
claude --worktree feature-name
```

- Initialize dependencies and local configuration separately. Worktrees isolate files, not services or databases.
- Review and merge separately; preserve changes and ignored files before cleanup.
- [Claude Code worktree documentation](https://code.claude.com/docs/en/worktrees).
