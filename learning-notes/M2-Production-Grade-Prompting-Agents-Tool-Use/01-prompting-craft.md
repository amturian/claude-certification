# 01 – Prompting Craft

Status: draft complete; module-end review pending.

## TL;DR

Diagnose the failure before repairing a prompt. Prefer the smallest effective change.

## Prompt repair decision table

| Symptom | Technique | Fix |
|---|---|---|
| Wrong output form (e.g. prose instead of JSON) | Output constraint | Specify fields, format and whether extra text is allowed. |
| Role, scope or tone drifts across turns | System prompt | Clarify stable behavioral instructions. |
| Task understood but desired pattern is not reproduced | Few-shot examples | Show representative input-output demonstrations when a description is insufficient. |
| Happy path works but unusual inputs break it | Variant constraint | Define the edge-case behavior or demonstrate the variant. |

## Example

A ticket classifier returns prose and invents labels. Specify exactly the expected fields, allowed categories and urgency values, and require only a JSON object. Add examples if instructions alone do not achieve the desired behavior. Do not reuse the actual ticket as a demonstration.

## Output constraints vs structured outputs

| Natural-language constraint | API structured output |
|---|---|
| Requests a format or allowed values | Uses a supported schema to constrain successful structured generation |
| Can be violated | Enforces schema compliance for a successfully completed structured response |

Illustrative JSON Schema fragment:

```json
{"type":"string","enum":["billing","technical","escalation"]}
```

Schema validity does not guarantee semantic correctness. Validate business rules separately.

## Exam traps

- A long prompt without demonstrations is still zero-shot.
- A system prompt addresses role, scope and behavior; it is not a universal hallucination fix.
- Choose examples for a missing pattern, not automatically for an unspecified output format.
- Natural-language output constraints guide behavior; supported API structured outputs enforce schema compliance, not factual accuracy.

## Recall

A classifier returns valid JSON but invents labels. What is the smallest prompt repair? What changes if schema compliance must be enforced?

Source: learner-provided M2 Prompting Craft material; original summary and illustrative example. Structured output distinction is a tutoring supplement; verify against current public API docs at review.
