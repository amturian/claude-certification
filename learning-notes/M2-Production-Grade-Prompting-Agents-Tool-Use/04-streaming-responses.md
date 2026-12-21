# 04 – Streaming Responses

Status: draft complete; module-end review pending.

## TL;DR

Streaming delivers incremental events. Assemble content blocks by index, retain message-level stop information, and distinguish a completed block from a completed message and a completed task.

## When to stream

Streaming improves time to first visible output for interactive applications. It can also support incremental processing and long requests. If incremental delivery provides no benefit, a non-streaming response can simplify application code. Streaming is not inherently limited to user-facing applications.

## Event lifecycle

| Event | Handler responsibility |
|---|---|
| message_start | Initialize message state and content collection; record initial metadata. |
| content_block_start | Initialize the block at its index; a tool-use block begins with its name and ID. |
| content_block_delta | Accumulate text, thinking or partial JSON fragments into the corresponding block. |
| content_block_stop | Finalize this block; parse accumulated tool input when the block closes. |
| message_delta | Record top-level updates, including stop_reason and usage. |
| message_stop | Mark normal message-stream termination and process the assembled response. |

This table covers the core events studied, not every possible event.

## Completion and failure

| Observation | Action |
|---|---|
| content_block_stop | Finalize only that block. |
| Connection ends before message_stop | Treat the stream as incomplete; surface failure rather than marking it successful. |
| message_stop + end_turn | Normal turn completion. |
| message_stop + max_tokens | Flag output-limit termination; do not silently present it as a complete answer. |
| message_stop + tool_use | Continue the tool-use workflow. |

An exception or error event also requires failure handling. A short response is not by itself evidence of a stream failure. Retrying should depend on actual failure semantics, not guessed response length.

## Code reading — TypeScript illustration

```ts
let completed = false;

for await (const event of stream) {
  // Other handlers assemble content and record stop_reason.
  if (event.type === "message_stop") {
    completed = true;
  }
}

if (!completed) {
  throw new Error("Stream interrupted");
}
```

This fragment illustrates terminal-event validation; it is not a full streaming implementation. It assumes iteration completes without throwing; a production handler must also handle exceptions and error events and inspect stop_reason.

Equivalent Python check:

```python
if not completed:
    raise RuntimeError("Stream interrupted")
```

## Tool input streaming

Collect input_json_delta fragments by content-block index. Parse the accumulated JSON when the corresponding block closes, validate arguments and execute only when the message and tool-use state permit it. Do not parse each fragment independently or mistake the first valid JSON substring for a complete tool call.

## Exam traps

- Block completion is not message completion.
- Connection closure is not proof of message completion.
- Message completion is not necessarily successful task completion.
- Increasing max_tokens does not fix a handler that stops at the wrong event.
- Read stop_reason from message-level metadata, not content_block_stop.

## Recall

1. What should happen if a connection closes after a block stops but before message_stop?
2. Where is the termination reason recorded?
3. When can accumulated tool input JSON be parsed?

Source: learner-provided M2 Streaming Responses event table and checkpoint discussion; original paraphrase and illustrative code. Exact SDK behavior and current event semantics are pending module-end documentation review.
