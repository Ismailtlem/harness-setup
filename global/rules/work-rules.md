# Work Rules

<!-- Use global CLAUDE.md or AGENTS.md for short instructions that apply across projects and most tasks (e.g., protect secrets). Use rule files for detailed procedures or instructions for specific tasks or file types (e.g., how to review and commit changes). -->

- Work on one feature at a time; run checks appropriate to the change before starting the next.
- Stay on the repository's default branch; do not create a separate branch.
- Stage only task-related changes when preparing an authorized commit; preserve existing staging and unrelated edits, including within the same file.
- *Review before committing.* When asked to commit a change, launch a new agent to do a code review of the changes using the most appropriate skill.
- Commit and push only when explicitly authorized; do not ask again for permission already granted.
- Use descriptive commit messages and push to `origin` on the default branch.
- If a push is rejected, report the blocker instead of bypassing branch protection.
- Do not amend commits or force-push unless explicitly requested.
- Report the branch, commit hash, and push result for Git operations actually performed.
