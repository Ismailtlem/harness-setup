# Project Agent Guide

`harness-setup` is a set of starter instructions and configuration for Claude Code, Codex, and other coding agents. It is Markdown and JSON plus one Python hook; there is no application or build.

## Layout

- `templates/`: blank per-project starter (`AGENTS.md`, `CLAUDE.md`, `docs/`). Placeholders are intentional.
- `global/`: user-level templates (global rules, subagents, hooks, settings, MCP).
- `examples/darindex-api/`: documentation snapshot of another project.
- `README.md`: installation steps; update it when files move or setup changes.

## Rules

- Editing `global/` does not change the live setup in `~/.claude` or `~/.codex`; do not edit those unless asked.
- Never edit the copied files in `examples/darindex-api/`; follow its [README](examples/darindex-api/README.md) to refresh them.
- Keep templates generic and free of personal details and credentials.
- `global/hooks/lint.py` runs on other people's repositories: no auto-fixes, installs, or passing secrets to linters.
- Verify claims about tool behavior against current official documentation.

## Verification

Run from the repository root:

- Python syntax: `python3 -c 'import ast; ast.parse(open("global/hooks/lint.py").read())'`
- JSON: `for f in global/*.json; do python3 -m json.tool "$f" >/dev/null || echo "FAIL $f"; done`
- Diff hygiene: `git diff HEAD --check`
- No automated tests; check changed Markdown links by hand and report it.
