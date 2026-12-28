# Evals & Judges

## TL;DR
Define success before implementation. Match the grader to the output and calibrate subjective scoring against humans.

## Design contract
Specify representative quality targets, failure categories and fallbacks, latency/cost limits and trust boundaries. Turn these into eval cases, telemetry and enforcement.

| Output | Grader |
|---|---|
| One canonical label | Exact match |
| Machine-checkable structure or values | Code |
| Open-ended faithfulness, completeness or tone | LLM judge with rubric |

An eval consists of inputs, expected behavior, grading logic and results. A golden set is a trusted reference set; holdout cases are not used to tune the feature. Run regression checks after changes; inspect per-case/category changes, not just averages. Change one variable at a time. A judge is another model call and can be inconsistent. Compare its ratings with human labels, investigate disagreement, refine rubric and examples, remeasure. Reasoning before scoring is a useful rubric pattern, not a guarantee of accuracy.

Example: JSON parsing and required fields are deterministic checks; semantic faithfulness may need human or calibrated judge assessment. Valid JSON does not prove truth.

## Exam traps
Manual demos do not establish generalization; a high average may hide a critical regression; a judge is not automatically trustworthy; a code grader cannot verify arbitrary subjective quality. A missing eval cannot be inferred merely from a runtime function without information about its test suite.
