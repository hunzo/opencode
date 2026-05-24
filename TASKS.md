# Agent Task Tracker

Use this file for multi-step OpenCode agent work that may span discovery, planning, implementation, review, verification, or documentation.

The goal is to keep visible progress outside agent memory so a stalled run can be resumed without guessing what already happened.

## Usage Rules

- Keep this file at the project root for the repository being changed. In this OpenCode config repository, keep the template/reference copy at the `opencode/` root. Do not move it into `opencode/agents/`, because every Markdown file in that directory is treated as an agent.
- Create or refresh the active task section before implementation starts.
- Update the status after each completed phase, before handing work to another agent, and after verification.
- Keep entries concise. This is an operational tracker, not a full transcript.
- Mark blockers explicitly with the command, file, permission, dependency, or decision that blocked progress.
- When the task is complete, move it to `Completed Tasks` or mark it `Done` with the final verification result.

## Status Values

- `Todo`: known work that has not started.
- `In Progress`: current active phase.
- `Blocked`: cannot continue without a missing dependency, permission, secret, service, or user decision.
- `Review`: implementation is done and needs review or verification.
- `Done`: completed and verified, or completed with clearly documented skipped checks.

## Active Tasks

<!-- No active tasks. -->

<!--
Template:

### <task title>

- Status: Todo | In Progress | Blocked | Review | Done
- Owner: orchestrator | senior-dev | <specialist agent>
- Started: YYYY-MM-DD
- Last updated: YYYY-MM-DD
- Goal:
- Scope:
- Constraints:
- Verification:

Phases:
- [ ] Discover context
- [ ] Plan implementation
- [ ] Delegate or implement
- [ ] Integrate changes
- [ ] Review
- [ ] Verify
- [ ] Document
- [ ] Final summary

Notes:
- YYYY-MM-DD: <short progress note>

Blockers:
- None
-->

## Completed Tasks

### Add Project Researcher Knowledge Base

- Status: Done
- Owner: orchestrator
- Started: 2026-05-23
- Last updated: 2026-05-23
- Goal: Add a research agent and project knowledge base workflow.
- Scope: Add `project-researcher`, create `KNOWLEDGE.md`, update orchestrator/context prompts, and document usage in README.
- Constraints: Keep documentation Markdown outside `opencode/agents/` unless it defines an agent.
- Verification: `git diff --check`; `stow -n . -t ~/.config`; `opencode agent list`

Phases:
- [x] Discover context
- [x] Plan implementation
- [x] Implement
- [x] Document
- [x] Verify
- [x] Final summary

Notes:
- 2026-05-23: Added `project-researcher` as a subagent for project history and `KNOWLEDGE.md` curation.
- 2026-05-23: Added `KNOWLEDGE.md` as a curated template/reference for this OpenCode config.

Blockers:
- None

### Standardize Agent Context Handoffs

- Status: Done
- Owner: orchestrator
- Started: 2026-05-23
- Last updated: 2026-05-23
- Goal: Standardize context management between agents with a shared JSON handoff format.
- Scope: Add a root context schema and update coordinator/context prompts to use it.
- Constraints: Keep documentation Markdown outside `opencode/agents/`.
- Verification: `git diff --check`; `stow -n . -t ~/.config`

Phases:
- [x] Discover context
- [x] Plan implementation
- [x] Delegate or implement
- [x] Integrate changes
- [x] Review
- [x] Verify
- [x] Document
- [x] Final summary

Notes:
- 2026-05-23: Found main coordination files: `README.md`, `agents/orchestrator.md`, `agents/context-manager.md`, and `agents/senior-dev.md`.
- 2026-05-23: Decided to use `CONTEXT.md` at the `opencode/` root so it is not loaded as an agent.
- 2026-05-23: Added `CONTEXT.md`, updated `context-manager` to return JSON, and updated coordinator prompts to require JSON handoffs.
- 2026-05-23: Verified JSON examples parse, `git diff --check` passed, and `stow -n . -t ~/.config` passed.

Blockers:
- None
