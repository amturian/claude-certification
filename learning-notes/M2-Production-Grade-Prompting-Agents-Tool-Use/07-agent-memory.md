# 07 – Agent Memory

Status: draft; technical review pending.

| Scope | Best fit | Trade-off |
|---|---|---|
| In-context | Short session with temporary state | Growing token use; no cross-session continuity |
| External storage | Exact durable or shared state | Retrieval latency and engineering complexity |
| Summarized memory | Compressed prior conversational knowledge | Omitted details lost |
| Stateless | Independent jobs | No cross-session continuity |

Combine patterns when needed. Stored state must be retrieved and supplied to the model. Caching does not supply persistent memory.

| Instructions | Loading pattern |
|---|---|
| CLAUDE.md | Applicable project-wide standards |
| SKILL.md | Task-specific instructions loaded on demand |
| In-context | Temporary instructions during the session |

Skills use progressive disclosure. According to the supplied course, subagents do not automatically inherit conversation history or Skills, but inherit permission context. Explicitly configure required Skills; verify runtime-specific behavior.

Recall: select a scope for independent classification, exact customer preferences, a conversational coach, and a temporary debugging session. Explain what survives and what is lost.
