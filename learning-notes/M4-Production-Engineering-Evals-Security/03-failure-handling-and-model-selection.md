# Failure Handling & Model Selection

## Error handling
Ask whether the identical request could succeed later.

| Class | Strategy |
|---|---|
| 429 rate limit | Honor retry-after if present; bounded backoff |
| 529 overload; transient 5xx/network timeout | Bounded retry if safe |
| 400 malformed, 401 auth, 403 forbidden, 404 missing | Correct cause; normally fail fast |
| Tool failure | Classify underlying failure; return tool_result with matching ID and is_error: true |
| HTTP 200 refusal | Inspect stop_reason; do not blindly retry |

Check current SDK retry policy, including connection errors and special statuses; course categories are not exhaustive. Coordinate SDK and application retries: 2 SDK retries and 3 app retries can mean 3 × 4 = 12 attempts. Never silently swallow failures. Use clean fallback or propagate actionable errors. Timeouts on side-effecting calls can leave uncertain outcomes; use idempotency/status checks.

## Retry checklist
Classification → remaining attempt/time/cost budget → retry-after if supplied → exponential backoff with jitter otherwise → wait → retry. Backoff grows delay (1,2,4,8 seconds); cap bounds calculated delay; jitter spreads clients across time. Do not sleep after final failure. If provider wait exceeds remaining deadline, fail/defer rather than retry early. Example conceptual TS delay in seconds: Math.random() * Math.min(cap, 2 ** attempt) (full jitter). Preserve original failure when exhausted.

## Model choice
Course baseline: Sonnet; evaluate higher capability when quality falls short, cheaper tier when it meets the quality floor. Haiku targets speed/cost; Opus and Fable are higher-capability tiers in supplied material. Verify lineup, IDs, pricing and options before use. Measure total task spend including iterations/retries, latency and downstream mistake cost, not per-token rate alone. A higher-tier model can use fewer tokens. Route mixed traffic on cheap signals; pin one model for uniform workloads. Pin versions and run regression evals before release; separate prompt and model changes.
