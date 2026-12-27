# Durable Project Context

Draft; course-derived summary.

| Mechanism | Loading/trigger | Purpose |
|---|---|---|
| CLAUDE.md | Main session startup | Universal constraints, conventions and commands |
| Rules | At startup if unscoped; matching paths if scoped | Area-specific guidance |
| Hooks | Configured lifecycle event | Deterministic script execution |
| Subagent | Delegation | Isolated task context |

Use /init to generate a starter CLAUDE.md, then review. Avoid bloating always-on context; move specialized workflows into Skills. Rules live under .claude/rules; paths YAML frontmatter determines scope, not subdirectory names.

Example frontmatter:
```yaml
---
paths:
  - "learning-notes/**/*.md"
---
```

| Hook | Use |
|---|---|
| PreToolUse | Inspect/block before execution; command exit 2 with stderr reason |
| PostToolUse | Format, test or log after execution; cannot prevent completed action |
| UserPromptSubmit | Validate request or inject context before processing |
| Stop | End-of-turn follow-up |
| Notification | Route notifications |
| SessionStart | Initialize state or validate environment |
| SessionEnd | Teardown or final audit |

Instructions influence behavior; correctly configured hooks enforce their covered actions. Do not assume a hook covers every possible route to a protected operation.

Course says Explore and Plan subagents skip CLAUDE.md and git status, general-purpose loads both; custom agents need explicit Skills in frontmatter. Isolated conversation history is not the same as permission isolation. Verify current runtime details.

References: https://code.claude.com/docs/en/memory ; https://code.claude.com/docs/en/hooks ; https://code.claude.com/docs/en/sub-agents

## Evidence-based AI code review (module recap)

Verify findings grounded in the diff against the cited lines. Treat claims about runtime effects, external services and dependencies as hypotheses until tests or other evidence support them. Supply project conventions to improve review relevance; put human approval before hard-to-reverse actions. A reviewer proposes findings, not an authorization to implement them.
