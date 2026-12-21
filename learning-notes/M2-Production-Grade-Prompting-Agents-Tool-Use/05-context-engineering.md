# 05 – Context Engineering

Status: draft complete; module-end review pending.

## TL;DR

Manage the information available to the model, not just its instructions. Measure context consumption before introducing management overhead. Compaction and subagent handoffs are the two principal strategies highlighted in this lesson.

## Context limit vs application budget

- Context limit: model-defined capacity, subject to the applicable model/API limits.
- Application context budget: an operational threshold selected by the team, potentially lower than the model limit.
- Conversation history, supplied document content, instructions, tool information and generated content consume context as applicable. History accumulates when retained and supplied to the model.

Example: for an illustrative 200,000-token context limit, an application could trigger compaction at 150,000 tokens, reserving room for subsequent work. This is a design example, not a recommended universal threshold.

## Strategy selection

| Strategy | What it does | When to apply | Continuity trade-off |
|---|---|---|---|
| Pruning | Rewind to an earlier message and discard later turns in the course's example. | Unproductive exploration or obsolete debugging branch. | Useful findings after the rewind point may be lost. |
| Compaction | Replace accumulated history with a condensed summary. | Continue the same task while approaching the context ceiling. | Details absent from the summary may no longer be available. |
| Clearing | Start with fresh conversation history. | Switch to a substantially unrelated task. | Previous session knowledge must be persisted separately if needed again. |
| Subagent handoff | Delegate a self-contained task to an isolated context and return findings. | Extensive exploration with a relatively small result. | Intermediate actions and evidence may be unavailable unless explicitly returned or recorded. |

Memory shortcut: remove, compress, reset, isolate.

## Compaction vs subagent handoff

| Compaction | Subagent handoff |
|---|---|
| Compresses accumulated context for an ongoing task. | Prevents delegated exploration from cluttering the main context. |
| Preserve essential state, decisions, constraints and evidence references. | Supply only necessary task context and request useful findings and evidence references. |
| Risk: loss of important detail. | Risk: loss of visibility into intermediate work. |

Illustrative scenario: a coding agent needs to inspect 50 files to establish a dependency. Delegate the investigation to a subagent and return the conclusion with relevant evidence references. Keep the source files accessible; avoid copying their full contents into the main context.

## Implementation distinctions

| Strategy | Claude Code | Messages API application |
|---|---|---|
| Compaction | /compact | Server-side compaction where supported, or application-managed summarization |
| Clearing | /clear | Start a fresh message history |
| Persistent information | CLAUDE.md for appropriate project instructions | Application-managed durable state and instructions |

The course describes API server-side compaction as beta. Verify current availability and model-specific behavior during module-end review.

## Architecture decision rules

- Measure actual token usage against the model limit and application budget.
- Design context management into long-running workflows that genuinely need it rather than patching it in after failures.
- Do not introduce compaction or subagent orchestration solely because a workflow has multiple steps.
- Preserve security constraints, current state, rejected hypotheses and relevant evidence references when summarizing.
- Prompt caching optimizes reuse of processing; it does not shrink the context window.
- Do not modify protocol-required signed thinking blocks during an active tool-use continuation.

## Recall

1. Which strategy fits an ongoing task nearing the context limit, and what can be lost?
2. Which strategy fits a large, self-contained investigation with a short result?
3. Why measure context usage before adding orchestration?

Source: learner-provided M2 Context Engineering tables and discussion; original paraphrase and tutoring examples. Model/API-specific details remain pending final technical review.
