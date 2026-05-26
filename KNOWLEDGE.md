# Project Knowledge

Curated notes for this OpenCode agent configuration. Keep this file concise and factual so agents can quickly understand what exists, what has changed, and what still needs attention.

Do not store secrets, private keys, tokens, passwords, full credentials, private URLs, or sensitive logs here.

## Summary

- This directory contains personal OpenCode global agent definitions under `agents/`.
- `orchestrator` is the primary agent for multi-step work and coordinates specialist subagents through the Task tool.
- `CONTEXT.md` defines a JSON handoff schema for passing concise state between agents.
- `TASKS.md` is the template/reference for project-local task tracking during multi-phase work.

## Architecture

- Agent files use Markdown frontmatter with `name`, `description`, `mode`, and optional `permission` rules.
- `agents/orchestrator.md` is the main routing and delegation policy.
- `agents/senior-dev.md` is the broad implementation lead and integration reviewer.
- Specialist agents are scoped by domain, such as frontend, API design, Python, Go, Docker, security, QA, and documentation.
- `agents/project-researcher.md` curates durable project knowledge and can maintain a project-local `KNOWLEDGE.md`.

## Key Workflows

- Use `orchestrator` for multi-step implementation, review, debugging, or cross-domain work.
- Use `context-manager` first when a task needs repository structure, stack, commands, tests, or ownership context.
- Use `project-researcher` when the work depends on what has already been built, previous decisions, project history, or a reusable knowledge base.
- Use project-local `TASKS.md` for active multi-phase work in the repository being changed.
- Use project-local `KNOWLEDGE.md` for durable facts, architecture notes, decisions, risks, and open questions.

## Important Files

- `README.md`: human-facing guide, agent list, usage examples, sync instructions, and workflow notes.
- `CONTEXT.md`: JSON handoff schema used between agents.
- `TASKS.md`: task tracking template/reference.
- `KNOWLEDGE.md`: curated knowledge base for this OpenCode agent config.
- `agents/orchestrator.md`: primary agent routing and coordination logic.
- `agents/project-researcher.md`: knowledge base research and curation agent.
- `agents/undo-agent.md`: reverses completed agent work via session-log.md and git revert.
- `session-log.md`: append-only log of completed agent work; one entry per task with git hash and undo command.

## Commands

- `stow -n . -t ~/.config`: dry-run symlink changes from the dotfiles repository root.
- `stow . -t ~/.config`: apply symlinks from the dotfiles repository root.
- `opencode agent list`: verify OpenCode loads the expected agents.
- `git diff --check`: check for whitespace errors before finalizing edits.

## Decisions

- Keep documentation Markdown files outside `opencode/agents/` unless they define agents, because OpenCode treats every Markdown file in that directory as an agent.
- Keep task tracking project-local for the repository being changed to avoid mixing unrelated project history into this global agent config.
- Use `KNOWLEDGE.md` for durable curated knowledge and `CONTEXT.md` for short task handoffs.
- `project-researcher` has two edit paths: `"KNOWLEDGE.md"` (repo-root path, used when working on any target project) and `"opencode/KNOWLEDGE.md"` (relative path used when the target is this dotfiles repo). Both are intentional to cover both contexts.
- `undo-agent` writes only to `session-log.md` (to mark entries as undone) and runs only `git revert` or `git checkout -- <file>`. It never runs destructive git commands. Orchestrator must confirm with the user before invoking undo for multi-file changes.
- `session-log.md` is project-local (created in the repo being changed). The copy at `opencode/session-log.md` is the template. Manual sync must include it alongside `CONTEXT.md`, `TASKS.md`, and `KNOWLEDGE.md`.

## Completed Work

- 2026-05-23: Added standardized JSON context handoff guidance.
- 2026-05-23: Clarified project-local task tracking and moved completed task history out of Active Tasks.
- 2026-05-23: Added `project-researcher` and this `KNOWLEDGE.md` template/reference.

## Known Risks

- Manual sync must include `CONTEXT.md`, `TASKS.md`, and `KNOWLEDGE.md`; copying only `agents/*.md` leaves referenced docs behind.
- Knowledge can become stale if agents append notes without curating old assumptions or dates.
- Agent permission formats depend on OpenCode behavior; verify with `opencode agent list` after changes.

## Open Questions

- Whether project repositories should always create `KNOWLEDGE.md` automatically, or only when a user asks for knowledge curation.
