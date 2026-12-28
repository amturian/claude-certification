# Testing & Tracing

| Level | Scope |
|---|---|
| Unit | Individual parser or helper |
| Functional | Feature behavior, e.g. one model call |
| Integration | Handoff between retrieval, prompt, model and parser |
| End-to-end | Whole user flow |

Eval measures quality; tests check expected behavior; trace shows what occurred and where. A parser exception identifies the failure location, not necessarily its cause. Compare actual payload with contract: upstream model output, schema, serialization or parser may be responsible.

Trace each step with duration, inputs/outputs as permitted, error and correlation ID. Redact sensitive data. Two passing components can fail at their seam.

## Retrieval decision
Simple lookup in stable corpus: single retrieval pass. Multi-step inquiry or changing evidence: consider iterative agentic search. A router may classify mixed workloads cheaply; skip it for uniform traffic or when overhead exceeds savings. Measure retrieval quality, freshness, latency and cost; these are trade-offs, not universal rules.
