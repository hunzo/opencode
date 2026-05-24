# Agent Context Schema

JSON envelope for context passed between OpenCode agents. Goal: consistent, resumable handoffs with enough state to continue work without replaying the full conversation.

Do not place this file in `opencode/agents/`, because every Markdown file in that directory is treated as an agent.

## Rules

- Send valid JSON only when an agent asks for a JSON context handoff.
- Keep values concise. Include file paths, commands, and decisions that affect the next agent.
- Do not include secrets, private keys, tokens, passwords, or unrelated transcript text.
- Preserve user constraints exactly when they affect implementation.
- Use `null` for unknown scalar values and `[]` for empty lists.
- **Default to the minimal envelope.** Promote to the full envelope only when the work spans multiple phases or needs durable tracking across agents.

## Minimal Envelope (default)

Use this for most single-handoff delegations. Small enough to paste into a Task prompt without bloating context.

```json
{
  "task": "short stable id and title",
  "goal": "one sentence describing what needs to happen",
  "constraints": [],
  "files": [],
  "verify": [],
  "return": "what the receiving agent should report back"
}
```

Field guide:

- `task`: short stable identifier so updates to the same work stay linked.
- `goal`: the outcome the receiving agent should produce.
- `constraints`: user requirements that must be preserved (style, scope, backwards-compatibility, etc.).
- `files`: paths or directories the agent should inspect or change.
- `verify`: commands or runtime checks the agent should run.
- `return`: the shape of the answer the caller needs (e.g., "updated envelope plus changed files," "review findings only," "implementation plan").

## When To Use Which

| Scenario | Envelope |
| --- | --- |
| One agent does one focused task and returns | Minimal |
| `context-manager` returning project summary | Minimal (with extra `repo_context` block if needed) |
| Single specialist implementation handoff | Minimal |
| Code review or research handoff | Minimal |
| Multi-phase implementation tracked across agents | Full |
| Resuming a stalled task | Full |
| Final summary handed back to orchestrator | Full (so orchestrator can verify all phases ran) |

Do not pass raw transcript history when either envelope is sufficient.

---

## Appendix: Full Envelope Schema

Use this only when the task spans multiple agents or phases and the caller needs durable cross-phase state. Most fields can be `null` or `[]` when not yet known. Update `task.status`, `task.phase`, `work.completed`, `verification`, and `blockers` before handing off. Include `next_actions` when the receiving agent must continue implementation, review, verification, or documentation.

```json
{
  "schema_version": "1.0",
  "handoff_type": "context | plan | implementation | review | verification | blocker | final",
  "task": {
    "id": "short-stable-task-id",
    "title": "short task title",
    "status": "todo | in_progress | blocked | review | done",
    "phase": "discover | plan | delegate | implement | integrate | review | verify | document | summarize",
    "owner": "orchestrator | senior-dev | context-manager | specialist-agent-name",
    "started_at": "YYYY-MM-DD or null",
    "last_updated": "YYYY-MM-DD"
  },
  "user_request": {
    "summary": "one sentence summary",
    "constraints": [],
    "acceptance_criteria": []
  },
  "repo_context": {
    "root": "repository root or null",
    "stack": [],
    "important_files": [],
    "existing_patterns": [],
    "commands": {
      "setup": [],
      "run": [],
      "test": [],
      "lint": [],
      "build": [],
      "other": []
    },
    "local_changes": [],
    "risks": []
  },
  "work": {
    "completed": [],
    "in_progress": [],
    "changed_files": [],
    "decisions": [],
    "assumptions": []
  },
  "delegation": {
    "recommended_agents": [],
    "assigned_agents": [],
    "handoff_notes": []
  },
  "verification": {
    "commands_run": [
      {
        "command": "command string",
        "result": "passed | failed | blocked | skipped",
        "notes": "short result notes"
      }
    ],
    "manual_checks": [],
    "not_run": []
  },
  "blockers": [
    {
      "type": "dependency | permission | secret | service | failing_check | decision | unknown",
      "description": "what blocks progress",
      "required_action": "specific action needed"
    }
  ],
  "next_actions": [
    {
      "owner": "agent or user",
      "action": "specific next step",
      "files": [],
      "verification": []
    }
  ]
}
```
