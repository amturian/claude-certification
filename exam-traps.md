# Exam traps — living reference

Original heuristics, not an official answer bank. Verify version-sensitive details.

| Tempting mistake | Better reasoning |
|---|---|
| Fewer prompts means safer automation | Match mode to risk; dontAsk and bypass are different |
| CLAUDE.md guarantees compliance | Instructions guide; enforce with permissions/hooks/runtime |
| Deny Read protects all access | Different tools/routes require appropriate restrictions |
| PostToolUse prevents action | It runs after action; use pre-execution controls |
| Skill automatically preloaded in every subagent | Check runtime and explicit configuration |
| Folder name scopes a rule | Use supported path-scoping metadata |
| Plugin installed implies portable | Test dependencies, paths, env and clean install |
| Marketplace allowlist registers catalog | Trust restriction and registration differ |
| stdio means config cannot be shared | Shared launch config differs from shared process |
| HTTP means OAuth | Transport is independent of identity/auth |
| Tool visible means authorized | Exposure and execution permission differ |
| OAuth callback is request origin | Callback is authorized return destination |
| New OAuth app on each deploy | Persistent environment registration; verify readiness |
| Remove leaked key from Git and done | Revoke/rotate; investigate and prevent recurrence |
| env.NAME in JSON substitutes secret | Use supported interpolation, e.g. ${NAME} in MCP config |
| Fix one defect by deleting valid controls | Preserve requirements; inspect final artifact |
| Audit logs prove all activity | Verify coverage, errors, sensitive-data redaction |
| Regional URL proves residency | Check entire processing/storage path |
| AI review predicts runtime with certainty | Test hypotheses against evidence |
| Parallel tool calls imply parallel execution | Model requests and app scheduling differ |
| Block stop means message complete | Check message_stop and stop_reason |
| Force tool call fixes wrong argument | Improve schema/description and structured recovery |
| Longer cache TTL fixes unique prefixes | Stable/layered breakpoints address mismatch |
| Files API reduces inference tokens | Reduces repeated upload bytes |
| Batch API is Promise.all | Different processing service and latency |
| Valid JSON proves factual accuracy | Schema is structural; verify semantic content |
| Course completion proves exam mastery | Objective-level fresh evidence required |

## M4 additions

| Tempting mistake | Better reasoning |
|---|---|
| Manual demos prove quality | Representative graded cases and holdout regression gate |
| JSON valid means answer correct | Separate structural and semantic checks |
| LLM judge is objective | Calibrate against human labels and measure agreement |
| Average unchanged means no regression | Inspect cases and categories |
| Parser exception proves parser bug | Trace payload and contract to root cause |
| No eval inside runtime function means no eval exists | Inspect test/CI evidence |
| Retry every exception immediately | Classify transient vs terminal; bounded delays |
| Fixed sleep is complete backoff | Honor retry-after; exponential, capped, jittered fallback |
| SDK retries plus app retries are additive | Nested attempts can multiply |
| Timeout means operation did not happen | Side effects may already have occurred; idempotency |
| Empty tool result is safe on failure | Explicit is_error and matching tool ID |
| HTTP 200 means task succeeded | Check stop_reason and content |
| max_tokens caps whole workflow | Separate aggregate budgets |
| Highest tier always best | Eval against quality, latency and cost constraints |
| Lower token price guarantees cheaper task | Measure total execution and downstream errors |
| Cache always saves | Writes cost more; reuse and exact prefixes matter |
| Batch and cache mutually exclusive | Can combine if supported and hits occur |
| More workers automatically better | Independent reasoning and measured benefit |
| Parallel API calls require subagents | Deterministic concurrency can suffice |
| 15x is a universal agent multiplier | Reported research observation, not formula |
| Optimize bill before reliability | Define reliability floor first |
| Untrusted page may choose write path | Data cannot authorize privileged action |
| startsWith validates filesystem containment | Canonical boundary and runtime protection |
| Hook protects every execution route | Verify actual tool and application coverage |
| Secret in environment ensures least privilege | Storage and authorization are distinct |
| Audit only successful actions | Record denied attempts and outcomes, redact secrets |
