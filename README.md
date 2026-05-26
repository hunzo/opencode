# OpenCode Agents

Personal OpenCode configuration and agent definitions.

Agent files live in `opencode/agents/`. Supporting documents live at the `opencode/` root.

## Architecture

One primary orchestration agent coordinates several specialist subagents:

```text
User
  |
  v
orchestrator
  |
  v
context-manager  (project structure)
  |
  v
project-researcher  (optional: durable project knowledge)
  |
  v
senior-dev  (plan + specialist breakdown)
  |
  v
specialist subagents  (implement + verify)
  |
  v
senior-dev / orchestrator  (integrate + review)
  |
  v
final answer
```

OpenCode agents do not need direct peer-to-peer messaging. The primary agent coordinates work by invoking subagents through the Task tool and passing relevant context between them.

For implementation work, the senior-dev plan is an execution plan, not the final deliverable. After `senior-dev` creates the plan, `orchestrator` should immediately delegate the concrete work to the relevant specialists, then verify and summarize. Stop at a plan only when the user explicitly asks for planning, review, or advice without implementation.

**Important:** OpenCode treats every `.md` file in the agents directory as an agent. Do not put documentation Markdown files inside `opencode/agents/`.

## Supporting Documents

- `CONTEXT.md` — JSON handoff schema. Minimal envelope by default; full envelope for multi-phase work.
- `TASKS.md` — project-local task tracker template for multi-phase implementation work.
- `KNOWLEDGE.md` — durable project knowledge curated by `project-researcher`.
- `session-log.md` — append-only log of completed agent work with git hashes for undo.

For each repository being changed, use a project-local `TASKS.md` to track multi-phase work, a `KNOWLEDGE.md` when durable architecture/decision context is useful, and a `session-log.md` to record completed agent work for audit and undo. The copies in this directory are the templates/references for OpenCode agent maintenance — do not move them into `opencode/agents/`.

`KNOWLEDGE.md` is for curated facts, architecture, decisions, risks, and open questions. Do not store secrets, tokens, passwords, private keys, full credentials, private URLs, or sensitive logs.

## Agents

The full specialist directory, mandatory delegation triggers, and routing playbooks live in [`agents/orchestrator.md`](agents/orchestrator.md). That file is the single source of truth — this README only lists the agents, their mode, and file path.

| Agent | Mode | File |
| --- | --- | --- |
| `orchestrator` | primary | `agents/orchestrator.md` |
| `senior-dev` | subagent | `agents/senior-dev.md` |
| `context-manager` | subagent | `agents/context-manager.md` |
| `project-researcher` | subagent | `agents/project-researcher.md` |
| `code-reviewer` | subagent | `agents/code-reviewer.md` |
| `undo-agent` | subagent | `agents/undo-agent.md` |
| `architecture-reviewer` | subagent | `agents/architecture-reviewer.md` |
| `microservices-architecture` | subagent | `agents/microservices-architecture.md` |
| `frontend-developer` | subagent | `agents/frontend-developer.md` |
| `ui-design` | subagent | `agents/ui-design.md` |
| `javascript-pro` | subagent | `agents/javascript-pro.md` |
| `api-designer` | subagent | `agents/api-designer.md` |
| `product-manager` | subagent | `agents/product-manager.md` |
| `qa-engineer` | subagent | `agents/qa-engineer.md` |
| `database-engineer` | subagent | `agents/database-engineer.md` |
| `performance-engineer` | subagent | `agents/performance-engineer.md` |
| `technical-writer` | subagent | `agents/technical-writer.md` |
| `python-pro` | subagent | `agents/python-pro.md` |
| `fastapi-developer` | subagent | `agents/fastapi-developer.md` |
| `golang-pro` | subagent | `agents/golang-pro.md` |
| `django-pro` | subagent | `agents/django-pro.md` |
| `security-engineer` | subagent | `agents/security-engineer.md` |
| `network-engineer` | subagent | `agents/network-engineer.md` |
| `system-administrator` | subagent | `agents/system-administrator.md` |
| `devops-pro` | subagent | `agents/devops-pro.md` |
| `docker-expert` | subagent | `agents/docker-expert.md` |

Subagents have `permission.task: { "*": deny }` so only `orchestrator` and `senior-dev` can delegate further. `orchestrator` has `edit: deny` for all project source files — it may only write to `TASKS.md`, `session-log.md`, and `KNOWLEDGE.md` directly; all other file changes must go through a specialist. Review-only agents (`code-reviewer`, `architecture-reviewer`, `microservices-architecture`, `security-engineer`, `ui-design`, `product-manager`) also have `edit: deny`. `undo-agent` can only write to `session-log.md` and run safe git commands (`git revert`, `git checkout -- <file>`).

## Usage

Start OpenCode and switch to the `orchestrator` primary agent, then describe the task normally:

```text
Use orchestrator to inspect this repo, split frontend, Go, Django, and Python work between agents, and summarize the verified result.
```

For narrow work clearly owned by one specialist, call it directly with `@`:

```text
@golang-pro inspect the Go module, package layout, tests, and service startup
@frontend-developer review the responsive layout for this page and verify the build
@docker-expert review Dockerfiles, Compose services, networking, volumes, and health checks
@code-reviewer review this diff for bugs, regressions, security risks, and missing tests
@project-researcher refresh KNOWLEDGE.md with completed work, architecture, risks, and open questions
```

### Full-stack example with orchestrator

```text
Use orchestrator to build a todo application and coordinate the work through subagents.

Requirements:
- Backend API with create, list, update, complete, reopen, delete
- Validation, consistent errors, documented request/response examples
- Frontend UI to view, add, edit, complete, filter, delete todos
- Responsive accessible UI with loading/empty/error/success states
- Dockerfile and docker-compose.yml for local development
- README updates with setup, run, test, and verification commands

After implementation:
- Start the app if possible
- Run relevant tests/build checks
- Verify at least one API path and the frontend route
- Stop any local services cleanly
- Report files changed, commands run, passed checks, failed checks, and blockers
```

The orchestrator picks the right specialists based on the routing matrix in `agents/orchestrator.md`. You do not need to enumerate them in the prompt.

## Recommended Workflow

For complex implementation work:

1. Use `orchestrator` as the primary agent.
2. Let it call `context-manager` first.
3. Let it call `project-researcher` when existing project knowledge, completed work, or architecture history matters.
4. Let it call `senior-dev` for the concise implementation plan, specialist breakdown, risk review, and verification strategy.
5. Let it immediately delegate focused implementation tasks to the relevant specialists.
6. Let it run final review and verification through `senior-dev`, `code-reviewer`, or the relevant specialist.
7. Review the final merged summary from `orchestrator`.

For narrow specialist work, call the subagent directly with `@agent-name`.

## Syncing To OpenCode

OpenCode reads global agents from `~/.config/opencode/agents/`.

This dotfiles directory is managed with GNU Stow from the dotfiles repository root:

```bash
stow -n . -t ~/.config   # dry run
stow . -t ~/.config       # apply
```

If files already exist in `~/.config/opencode/agents` as regular files, Stow will report conflicts. Resolve those before relying on symlinks.

For immediate manual sync:

```bash
mkdir -p ~/.config/opencode/agents
cp opencode/agents/*.md ~/.config/opencode/agents/
cp opencode/CONTEXT.md opencode/TASKS.md opencode/KNOWLEDGE.md opencode/session-log.md ~/.config/opencode/
```

Check what OpenCode currently loads:

```bash
opencode agent list
```

## Notes

- Keep specialist agents as `mode: subagent` unless they should be directly selectable as primary.
- Keep orchestration logic in `agents/orchestrator.md` (single source of truth for routing).
- Add new specialist agents by creating a Markdown file in `agents/` with frontmatter `name`, `description`, `mode: subagent`, and `permission.task: { "*": deny }`.
- If a new subagent should be callable by `orchestrator` or `senior-dev`, add it to their `permission.task` allowlists.
- Keep README and other documentation outside `agents/` so OpenCode does not register them as agents.
