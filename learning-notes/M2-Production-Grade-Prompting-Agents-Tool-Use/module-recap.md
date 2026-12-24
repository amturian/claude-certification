# M2 – Module Recap

Status: draft; technical review pending.

| Objective | Essential decision |
|---|---|
| Prompting | Diagnose failure type; role drift vs format vs missing examples; schema enforcement for required structure |
| Thinking | Match reasoning effort to task; preserve required thinking blocks unchanged |
| Tool use | Disambiguate descriptions including exclusions; preserve roles, IDs and result grouping |
| Streaming | Assemble blocks; commit only complete messages; inspect stop reason |
| Context | Measure realistic tool output sizes; rewind, compress, clear or delegate |
| Construction | Code-directed path vs model-directed path; design oversight and hard limits |
| Memory | Choose persistence and retrieval strategy; separate state from reusable instructions |
| Ingestion | Select asset representation by reuse and API by latency requirement |

Structured output compilation and schema overhead, model-specific image token accounting, API/runtime details and exact pricing/limits require official documentation verification. Do not treat course illustrative timings or production size ratios as universal facts.

Review using fresh scenarios and code tracing, not just rereading. See [exam strategy](../../exam-handy-strategy.md).

## Spaced review priorities

1. Reconstruct the client tool-use loop with roles, matching IDs, complete assistant content and grouped results; distinguish concurrent execution from parallel calling.
2. Select memory scopes and distinguish subagent permission inheritance from context and Skill isolation.
3. Contrast pruning, compaction, clearing and delegation; state what can be lost.
4. Distinguish network bytes from inference tokens; select ingestion and processing independently.
5. Explain message_stop vs stop_reason, deterministic exit conditions and structured output enforcement.

Use fresh scenarios and short code traces; avoid repeating an identical question as evidence of mastery.
