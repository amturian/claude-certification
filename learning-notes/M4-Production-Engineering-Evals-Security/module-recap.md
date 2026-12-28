# M4 recap

Set measurable quality before building; choose matching graders and calibrate subjective judges. Test at the correct layer and trace actual handoffs. Classify failure before retrying and keep tool errors visible. Choose model via evals. Measure usage before optimizing; cache stable prefixes, batch offline work, fan out only when useful. Treat untrusted content as data and enforce least privilege outside model discretion.

## Decision rules
- Exact label → exact match; structured constraints → code; subjective quality → calibrated judge.
- Passing components, failing handoff → integration test; failure location → trace.
- Transient error → bounded retry; terminal → fix/propagate; tool error → is_error.
- Interactive → stream; offline volume → batch; repeated prefix → cache.
- Independent API operations → parallel calls; independent reasoning → consider workers.
- Instructions guide; runtime controls enforce; audit records.
- Quality and operational reliability are constraints, not optional cost trade-offs.

## Review
Independent scenario MCQs first, with plausible distractors and stated selection count. Test retry classification and timing, streaming terminal semantics, cache placement and calculation, eval calibration and release gates, independent tasks vs tool calls, least privilege and trust boundaries. Separate missing evidence from actual defects. Check current official docs before final answer keys. See root competency map for coverage and remaining gaps.

Course completed; mastery and technical verification pending. Security notes derive from supplied recap and checkpoints, not the full teaching screen. No private scores included.
