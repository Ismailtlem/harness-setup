# Darindex API documentation example

[Darindex API](https://github.com/Ismailtlem/darindex-api) is the real project behind this example. The following files are copied byte-for-byte from that repository, after correcting verified documentation issues there first:

- [AGENTS.md](AGENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Coding Standards](docs/CODING-STANDARDS.md)
- [API conventions](docs/API.md)
- [Testing Standards](docs/testing-standards.md)

This README is an explanatory wrapper, not a copied Darindex API document. There is no fictional application or rewritten version of the source guidance here.

## Reading the snapshot

This is a documentation-only snapshot, not an application checkout. Commands, paths, workflow rules, and configuration references in the copied files belong to Darindex API, not `harness-setup`. Links to `pyproject.toml` and `tests/` require the source checkout; those implementation files are intentionally not duplicated. Likewise, `PROGRESS.md`, `DECISIONS.md`, `.ignore`, and user-global rules are source-project context, not included configuration.

Darindex API has no tracked `CLAUDE.md`, so this example does not add one. For a new Claude Code project, the root starter's [CLAUDE.md](../../CLAUDE.md) demonstrates the separate `AGENTS.md` import.

## Refreshing the example

1. Review the current source documentation against Darindex API's implementation.
2. Fix any verified issues in Darindex API first.
3. Copy its `AGENTS.md` and the four topic docs listed above here without editing their contents.
4. Compare source and destination bytes and validate the links in the source checkout. Do not copy credentials, local settings, application data, or progress notes.

To adapt guidance for a different project, use the root [starter instructions](../../README.md#project-setup--per-repository); this example records a real project's documentation rather than generic defaults.
