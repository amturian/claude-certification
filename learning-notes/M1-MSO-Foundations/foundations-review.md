# MSO Foundations — provisional module review

Status: draft; based on tutoring discussion, not full course content.

## Essentials

| Concept | Mental model |
|---|---|
| Tokens | Units of model input and generation; billing depends on token category and pricing. |
| Context window | Capacity for the context and generation under model/API limits. History, instructions and documents occupy space. |
| Temperature | Changes the probability distribution used for sampling; zero does not guarantee determinism or correctness. |
| Top-k | Restricts eligible next-token candidates to the k highest-ranked candidates. |
| Top-p | Keeps the highest-ranked candidates until cumulative probability reaches or exceeds p. |
| Zero/one/few-shot | No, one, or multiple demonstrations, respectively. |

## Decision rules

- Compaction summarizes context; pruning removes unnecessary content; retrieval fetches relevant external evidence. Preserve constraints, findings and rejected hypotheses with evidence references.
- Cached tokens still occupy the context window. Caching optimizes reuse of processing, not memory or context capacity.
- Choose model and effort against task quality, latency, cost and capability requirements. Haiku, Sonnet and Opus are useful starting points for different complexity levels, not fixed rules.
- Consider routing simple tasks to smaller models and escalating difficult cases. Evaluate the final system rather than assuming savings or quality.
- Start with a clear prompt; add representative examples only when they improve measured outcomes.

## Exam traps

- Top-p is cumulative next-token probability, not factual confidence.
- Top-k is not the number of generated tokens.
- A long prompt with no demonstrations is still zero-shot.
- Consistency is not correctness.

## Recall

1. Given probabilities 40%, 30%, 20%, 7%, 3%, which candidates remain for top-p 0.75?
2. Can caching make 190k input tokens fit alongside 20k output in a 200k context budget?
3. Why preserve rejected hypotheses during compaction?

Sources: learner's M1 discussion and course overview; exact lesson mapping and model-specific limits require review.
