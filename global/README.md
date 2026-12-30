# Optional Claude Code configuration

## Frontend design skill

- Anthropic's [frontend-design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) skill helps create distinctive frontend interfaces. It complements framework-specific agents such as VoltAgent's React specialist.
- Install globally for Claude Code:

```bash
claude plugin install frontend-design@claude-plugins-official --scope user
```

- Restart Claude Code, then ask: “Use frontend-design to build this interface.” This repository documents the installation; it does not install or vendor the plugin.

## Subagents

- [agents/](agents/) holds `principal-engineer`, `backend`, `frontend`, and `devops` definitions.
- Copy the ones you want to `~/.claude/agents/` (all projects) or `.claude/agents/` (one project), without overwriting existing files:

```bash
mkdir -p ~/.claude/agents && cp -n global/agents/*.md ~/.claude/agents/
```

- Restart Claude Code if they do not appear.

## Hooks and settings

- Follow [hooks/README.md](hooks/README.md) to install the two hooks and merge [settings.json](settings.json) into `~/.claude/settings.json`.
- The settings template includes hook registrations and example `permissions.deny` rules for `.env` and credential files. Add the paths your projects use. These rules cover Claude's file tools and some shell commands, not every way of reading a file; use sandboxing for OS-level enforcement. Personal provider/model configuration, credentials, and plugin choices are intentionally excluded.
- Restart Claude Code after installation and check `/hooks`.

## GitHub MCP

- [mcp.json](mcp.json) mirrors the configured GitHub HTTP server, replacing its credential with `${GITHUB_PERSONAL_ACCESS_TOKEN}`.
- Set that environment variable securely before launching Claude Code; use a token restricted to the repositories and permissions you need. Never put the actual token in this repository.
- Register the server globally with the following command; the single quotes preserve the environment-variable placeholder:

```bash
claude mcp add-json --scope user github '{"type":"http","url":"https://api.githubcopilot.com/mcp/","headers":{"Authorization":"Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"}}'
```

- If `github` is already registered, inspect it with `claude mcp get github` rather than replacing it blindly. Do not share output containing credentials.
- User-scoped MCP registration is stored in `~/.claude.json`, not `settings.json`. The template is not loaded automatically; do not overwrite that file with `mcp.json`.
- Restart Claude Code and check `/mcp`. Installation and authentication were not performed by this setup.
