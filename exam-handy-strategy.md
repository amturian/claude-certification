# Exam Handy Strategy

Living reference of tutoring heuristics, not official exam rules.

## Decode the wording

| Wording | What to look for |
|---|---|
| Most directly | Root cause, not a workaround |
| Best | Meets all requirements |
| Guarantee | Structural or programmatic enforcement within its actual scope |
| Minimize | Optimize the specified metric |
| First | Appropriate initial action |
| NOT | Identify the exception |

## Architecture and API decision rules

- Unpredictable input does not imply unpredictable execution. Predefined branches can be workflows; model-directed exploration is agentic.
- Instructions guide; schemas enforce structure, not semantic truth. JSON outputs constrain final responses; strict tool use constrains arguments.
- Parallel tool calling is multiple independent requests in one assistant turn; concurrent execution is an application decision. Promise.all does not guarantee CPU parallelism.
- Preserve the full assistant content, match every tool_result to its tool_use ID, group results in the following user message.
- Block complete is not message complete; message complete is not task complete. Check message_stop and then stop_reason.
- Rewind → pruning; continue same task → compaction; unrelated task → clearing; self-contained exploration → subagent.
- Context capacity is not cost efficiency. Caching reduces repeated processing cost, compaction reduces context size, storage provides persistence.
- Memory: independent jobs → stateless; temporary state → in-context; exact durable state → external storage; compressed prior conversations → summarized memory.
- Always-needed project instructions → CLAUDE.md; task-specific expertise → Skill; temporary instructions → in-context.
- Per course: subagents isolate history, inherit permission context, and need explicit Skill configuration when required. Verify runtime specifics.
- HITL before irreversible actions; deterministic iteration/time/token/cost limits independently of model termination.
- Files API avoids repeated byte transmission, not inference token costs. One-off image → base64; stable public URL → URL; reused file → Files API.
- Immediate response → standard Messages API; offline workload → consider Message Batches API. A loop over synchronous calls is not batch API processing.

## Payload, context and pricing are different

| Mechanism | Primary optimization |
|---|---|
| Files API | Transfer fewer bytes by uploading once and referencing the file |
| Prompt caching | Reduce repeated input processing cost/latency on eligible cache hits; not context size |
| Compaction | Reduce context tokens by condensing history |
| Image resizing | Reduce visual tokens, subject to readability and model limits |
| Message Batches API | Lower inference pricing for offline workloads; delayed results |

Ingestion (base64, URL, file_id) and processing (standard Messages API, Batches API) are independent choices. Beta does not mean unusable; check required opt-in headers and supported platforms in current documentation.

## Agent code debugging checklist

| Layer | What to verify |
|---|---|
| Schema | Purpose, selection and exclusion conditions, output and argument requirements |
| Streaming | Terminal event verified before committing history; required content and signatures preserved |
| Context | Roles, ordering, matching IDs, full assistant content, grouped results |
| Memory | Growth across sessions, persistence, selective retrieval |
| Orchestration | Stop reasons, error handling, independent exit limits |
| Safety | Authorization and approval before risky actions |

**Answer format: Location → Violation → Consequence → Fix.**

Trace state mutations; check whether flags are consumed and filters remove required blocks. Simulate zero, one and multiple tool calls, interrupted streams, errors and repeated sessions. Verify the reference answer against the actual code. Do not infer a precise context exhaustion point without token counts and model limits.

## M3 configuration and integration decisions

- Permission mode sets baseline approval behavior; rules refine individual actions; sandbox limits access. No prompts can mean deny (dontAsk) or bypass (bypassPermissions): distinguish them.
- Universal instructions: CLAUDE.md. Path-specific guidance: rules with paths frontmatter, not folder placement. On-demand procedure: Skill. Deterministic action: hook. Delegated isolated investigation: subagent.
- PreToolUse can block before execution (exit 2 for command hook); PostToolUse cannot undo execution. Check hook coverage rather than assuming a written instruction is enforced.
- Explicit-only Skill: disable-model-invocation. Installable versioned bundle: plugin. Distribution catalog: marketplace. Allowlisting sources is not registering them; extraKnownMarketplaces registers them.
- Project script: CLAUDE_PROJECT_DIR; bundled plugin script: CLAUDE_PLUGIN_ROOT. Bundle dependencies, document required environment variables and test clean installation.
- MCP transport is communication; scope is configuration distribution. A shared stdio launch configuration is not a shared running process.
- MCP tool exposure is not execution permission. Keep credentials out of version control; revoke/rotate exposed secrets.
- Prompt cache breakpoint marks the end of a stable prefix (tools, system, messages). Cache hits reduce repeated processing cost, not context occupancy.
- Retrieval failures: chunking, matching (semantic vs lexical), assembly. Choose indexed retrieval or iterative search based on freshness, workload and trade-offs.

## Enterprise and artifact correction

- OAuth callback mismatch: compare exact environment callback with provider registration; separate staging/production identities where required; validate before release.
- Leaked secret: revoke/rotate, investigate exposure, externalize value. Deleting a commit is not revocation.
- Audit after action, enforce before action. Redact logs and verify coverage; region endpoint alone does not establish residency.
- Review findings grounded in actual diff; validate runtime claims with tests before acting.
- After editing config, compare every original requirement with resulting artifact. Retain valid rules and use supported interpolation (not literal env.NAME).
- Place cache breakpoints by change cadence; longer TTL does not fix a changing prefix.

## Mandatory assessment planning

Use the official guide and objective map before generating questions. Assess fresh application and artifact correction, not just recognition. Review errors by cause (concept, syntax, requirement omission, careless reading, unsupported inference), then delayed transfer. See exam-traps.md and quick-exam-guide.md.

## Mock exam technique

- Repeated questions measure progress but may reflect familiarity; fresh timed questions carry more weight.
- During timed mocks, do not consult notes or AI and do not receive feedback until completion.
- Mark uncertainty and revisit flagged items if time permits. Read the actual constraints before choosing a plausible architecture.
- Official domain weights are not module weights. Coverage is not mastery; recognition is not unaided recall.

## M4 production decision checklist

| Layer | Ask |
|---|---|
| Eval | Representative cases? Appropriate grader? Human calibration? Regression gate? |
| Testing/tracing | Which seam failed? Location vs root cause? |
| Retry | Classification, retry-after, backoff/cap/jitter, budget, ownership? |
| Model | Quality floor, total task cost, latency, release regression? |
| Cost | Per-call usage including cache, latency, failures; dominant driver? |
| Orchestration | Independent operations or independent reasoning? Global/worker limits? |
| Security | Untrusted data crossing authority boundary? Deterministic enforcement, scoped identity, secrets, audit? |

- Retry only safe transient operations. Respect provider wait or stop if deadline cannot accommodate it. No sleep after last attempt. SDK × app retries can multiply.
- Cache calculation: one write plus hits; compare with uncached prefix cost, account for misses and other tokens. Breakpoints by change cadence. Offline batch can combine with caching.
- Choose fixed application-owned paths if dynamic input is unnecessary. Verify every privileged execution route, including direct application writes. Audit blocked and executed actions.
- Don't infer an absent test suite from a runtime function. Distinguish evidence, hypothesis and missing context. Read selection count; choose fixes that satisfy all constraints, not merely plausible improvements.
- Prefer fresh scenario MCQs; exact terminology recognition is sufficient when options supply names. Retest mechanisms after delay; separate syntax/terminology/attention from concept errors.

## Assessment integrity

- Use the official Developer blueprint and samples for scope and style. Older Architect practice material can inspire competing mechanisms and scenario classification, but cannot calibrate current live difficulty or format.
- Distinguish item score from evidence strength. Easy elimination and repeated principles are weak evidence of application. Prefer plausible near-miss fixes, real trace/config/code diagnosis, and root-cause discrimination.
- Check the question before judging the learner: one defensible keyed set, complete premises, technically verified alternatives, no answer cues. Exclude defective items transparently. Keep incorrect, uncertain and unanswered results distinct; confirm error causes by follow-up.
- Report tested subskills, missing scope and evidence quality; use independent fresh timed mocks for readiness. Do not invent timing or passing probabilities.
