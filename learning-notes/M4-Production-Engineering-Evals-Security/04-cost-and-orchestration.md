# Cost & Orchestration

## Measure before optimizing
Record per-call input/output/cache usage, latency and success/failure; aggregate per request and flow. Include failed calls in error-rate denominator. Identify dominant cost driver before choosing model, context reduction, caching, batching or fewer calls.

## Streaming
Accumulate deltas by block index, parse complete tool arguments, verify message_stop and read stop_reason from message_delta. Do not commit partial interrupted history or execute incomplete arguments. Preserve assistant blocks and matching tool IDs. Retry interrupted requests only with safe side-effect handling. Streaming improves perceived latency, not inherently inference cost.

## Prompt caching
Exact stable prefix; order tools/system/messages by change cadence. Automatic top-level caching vs explicit block markers: verify platform support. Stable repeated content, enough tokens for model threshold, reuse within TTL. Course pricing assumptions: 5m write 1.25x, 1h write 2x, read 0.1x base input; verify current rates. For N requests with one write and N-1 hits, normalized prefix cost = write multiplier + 0.1(N-1), versus N uncached. 5m saves with one hit; 1h with two. Layer breakpoints for different change cadences; longer TTL cannot repair unique prefixes. Cache does not shrink context or make updated input stale; stale application-supplied data is a separate issue.

## Batch
Offline high-volume workload: asynchronous Message Batches API; confirm discount and limits. Can combine batch pricing and cache hits when supported; actual hits depend on scheduling. Interactive response: realtime/streaming.

## Orchestrator-worker
Plan → independent workers with separate contexts → synthesize. Parallel reasoning is justified by decomposability, quality or context isolation, not popularity. Independent simple API checks use concurrent tool calls or deterministic code, not necessarily agents. Tightly coupled work often benefits from one agent. Course cites a roughly 15x token comparison to normal chat in a research system; not universal or a fixed per-worker multiplier. Measure actual tokens, coordination and retries. Consider cheaper workers with a stronger lead if evals justify it.

Every worker needs bounded retries, timeouts, tool/token budgets and failure policy; global limits also needed. Promise.all rejects on first rejection without automatic cancellation; allSettled can support explicitly permitted partial results. These are illustrative TypeScript engineering notes.

## Reliability floor
Define acceptable quality, error rate and latency before reducing cost. Regression eval and operational metrics gate changes. Optimize within constraints, not at the expense of silent failures.
