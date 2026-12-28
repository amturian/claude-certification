# Cumulative debugging

Original scenario pattern: fetch external content, read local notes, generate a summary and call a model. Review three layers independently.

| Layer | Failure pattern | Fix |
|---|---|---|
| Evaluation | Only manual demos, no graded reference cases (requires evidence about test suite) | Representative golden/holdout cases and regression gate |
| Error/cost | Catch-all immediate retries | Classified bounded retries, retry-after, capped backoff/jitter, terminal propagation |
| Security | External content decides privileged destination | Application-owned path, deterministic enforcement, scoped identity and audit |

Do not infer missing tests solely because runtime code contains no test code. A comment stating a hook or eval exists is not an implemented control. Verify coverage and run tests.

Extra checks: max_tokens is per-call output ceiling, not workflow budget; retries stop on success but may incur repeated spend; account for SDK retry multiplication. Handle exhausted attempts, empty or non-text content, refusal/truncation. Local variables are not model context unless explicitly included. Preserve required data flows.

Answer format: Location → violated contract → consequence → fix → verification. Distinguish observed defect from unsupported hypothesis.
