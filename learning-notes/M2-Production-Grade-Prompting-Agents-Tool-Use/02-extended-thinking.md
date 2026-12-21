# 02 – Extended Thinking

Status: draft complete; module-end review pending.

## TL;DR

Match reasoning effort to task complexity. Preserve signed thinking blocks unchanged during a tool-use continuation.

| Task | Decision | Trade-off |
|---|---|---|
| Complex multi-step reasoning or dependent planning | Enable thinking; match effort to depth | More reasoning may improve quality but costs tokens and time. |
| Mechanical extraction, classification or conversion | Usually leave off | Extra reasoning may not justify overhead. |
| Agent planning across dependent tool calls | Consider thinking at planning stage | Better planning may reduce downstream tool-selection mistakes. |

## Carry-back rule

In an extended-thinking tool-use continuation, preserve the original assistant content including thinking and redacted thinking blocks. Return the blocks exactly as received, including signatures, rather than editing, summarizing or dropping them. Return the matching tool results in the following user message.

```text
Claude -> [thinking + signature, tool_use]
Application -> execute client tool
Next request -> original assistant blocks + user tool_result
```

The signature protects integrity; redacted blocks are opaque and must also remain unchanged. Do not confuse context pruning with permission to modify protocol-required blocks. Model-specific thinking behavior and handling of earlier completed turns should be checked against current documentation.

## Decision rules

- Model choice and thinking effort are separate decisions.
- Use only the reasoning effort justified by task complexity and quality requirements.
- For multi-tool planning, budget for the reasoning needed to choose and sequence actions; avoid unnecessary reasoning on mechanical subtasks.
- Redacted thinking is opaque, not disposable. Preserve signed blocks in the active tool-use continuation.

## Recall

Why is dropping a signed thinking block during a tool-use continuation not a valid context optimization?

Source: learner-provided M2 Extended Thinking material, including carry-back rule; original summary. Official reference for review: https://platform.claude.com/docs/en/build-with-claude/extended-thinking
