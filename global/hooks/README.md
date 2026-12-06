# Claude Code hooks

- Copy `lint.py` to `~/.claude/hooks/lint.py` and merge the `hooks` entries from [settings.json](../settings.json) into `~/.claude/settings.json`. Preserve existing settings and hooks.
- **Stop:** checks staged, unstaged, and untracked files with configured repository-local linters. A lint failure blocks stopping once; errors and skipped checks are reported, not treated as passes. No auto-fixes or installations.
- **Notification:** uses the inline `notify-send` command in the settings template for permission and idle prompts; there is no second script. Requires Linux desktop notifications (`notify-send`, commonly provided by `libnotify`).
- Lint prerequisites: Git, Python 3.11+ at `/usr/bin/python3`, and repository-local linter executables/configuration. Only enable it for trusted repositories: linters and their configuration can execute code.
- The copied lint hook retains its original Node path, `~/.nvm/versions/node/v24.21.0/bin`; adjust it in your installed copy if your Node installation differs.
- Existing live hook files and settings are not changed by this template.
