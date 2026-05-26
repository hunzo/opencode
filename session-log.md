# Session Log

Append-only record of completed agent work. Each entry contains enough context to understand and reverse changes.

Keep this file at the project root for the repository being changed. The copy in this `opencode/` directory is the template/reference — do not move it into `opencode/agents/`.

Do not store secrets, tokens, passwords, private keys, or sensitive credentials here.

## Format

```
### YYYY-MM-DDTHH:MM | task-id | owner-agent

- **Agents used:** list of agents that did work
- **Files changed:** list of file paths
- **Commands run:** list of commands (builds, tests, migrations, etc.)
- **Git hash:** commit hash, or `uncommitted`
- **Undo:** `git revert <hash>` or specific steps to reverse
- **Summary:** one sentence describing what changed and why
```

Mark a reversed entry by appending `**Undone: YYYY-MM-DD**` to the entry — do not delete it.

## Entries

<!-- Orchestrator appends entries here after each completed task. -->
