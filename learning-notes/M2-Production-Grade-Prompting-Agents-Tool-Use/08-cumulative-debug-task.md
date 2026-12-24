# 08 – Cumulative Debug Task

Status: draft; technical review pending.

Use the shared [agent debugging checklist](../../exam-handy-strategy.md).

## Typical bugs

| Location | Violation | Consequence | Fix |
|---|---|---|---|
| Generic tool description | Ambiguous selection | Wrong tool | Clarify purpose and exclusions |
| Completion flag set but unchecked | Partial message may be committed | Invalid history or incomplete tool call | Validate stream completion before mutation |
| Filter removes thinking blocks | Required carry-back content altered | API continuation may fail | Preserve required blocks and signatures unchanged |
| Tool results appended individually | Results not grouped in next user turn | Invalid protocol structure | Collect all matching results into one user message |
| All historical transcripts replayed | Unbounded context growth | Increasing cost/context exhaustion | Selective durable storage or summarization |
| Unbounded loop | No deterministic termination | Excess time/cost | Enforce limits and handle stop reasons |

These are original summaries, not reproduced course code. When reviewing an answer, verify whether an assistant message is actually missing or merely incomplete; do not assert missing code when it is present. Exact exhaustion timing depends on real token counts and model limits.
