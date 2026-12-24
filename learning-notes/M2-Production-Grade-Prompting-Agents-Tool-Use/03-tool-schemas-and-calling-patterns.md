# 03 – Tool Schemas Claude Selects Correctly: Definition, Loop, and Calling Patterns

Status: draft complete; module-end review pending.

## Mental model

For client tools, Claude requests a function with arguments; the application executes it and returns the result. The model does not run the application function itself.

## Content blocks

| Block | Role | Contains / handling |
|---|---|---|
| text | assistant | Preserve alongside tool calls in the original assistant content array. |
| tool_use | assistant | Tool name, generated unique id and input arguments. |
| tool_result | user | Matching tool_use_id, result content and optional is_error flag. |
| thinking | assistant | Preserve signed thinking and redacted thinking blocks unchanged during tool-use continuation. |

Every client tool call needs a matching result in the immediately following user turn. Multiple results are correlated by ID, not array position. Put results before other user text if present; verify exact API rules at review. Never invent a replacement tool ID.

## Illustrative TypeScript loop fragment

```ts
// response is the original assistant response from the API.
messages.push({ role: "assistant", content: response.content });
const calls = response.content.filter(b => b.type === "tool_use");
const results = await Promise.all(calls.map(async call => {
  try {
    const value = await executeAllowedTool(call.name, call.input);
    return { type: "tool_result" as const, tool_use_id: call.id,
      content: JSON.stringify(value) };
  } catch {
    return { type: "tool_result" as const, tool_use_id: call.id,
      content: "Tool execution failed", is_error: true };
  }
}));
messages.push({ role: "user", content: results });
```

Illustration assumes independent authorized calls and a tool-use response. A production loop needs stop_reason handling, validation, authorization, error handling and iteration limits. This is a fragment, not a complete executable agent loop.

## Tool schema decisions

| Decision | Rule | Reason |
|---|---|---|
| Dependencies | Separate dependent calls into successive turns; run independent calls concurrently when safe. | A dependent argument may not exist until the earlier result arrives. |
| Required fields | Require only genuinely necessary arguments. | Avoid forcing guesses for unknown optional data. |
| Optional fields | Allow omission when defaults or meaningful absence exist. | Reduces unnecessary fabricated arguments. |
| Description | Explain purpose, selection trigger and return value; include input examples if format matters. | Helps discriminate similar tools. |
| Overlapping schemas | Distinguish tool names, domains and triggers. | Identical parameter types cannot convey different purposes alone. |

The course suggests roughly 3–4 sentences per tool description as a guideline. The course also introduces disable_parallel_tool_use for limiting parallel calls; check current tool_choice configuration and semantics before implementation.

```ts
// Dependent
const customer = await getCustomer(email);
const orders = await getOrders(customer.id);
// Independent
const weather = await Promise.all([getWeather("Paris"), getWeather("London")]);
```

## Parallel calling is not CPU parallelism

- Model: can emit several independent tool_use blocks in one assistant turn.
- Application: may execute safe independent calls concurrently; Promise.all aggregates promises and does not create CPU threads or guarantee parallelism.
- Protocol: return all matching results together in the next user message, even if execution was sequential.
- If a second tool needs a value that only the first result provides, make a later model turn with the result before requesting the dependent call.

Reconstruct from memory: user request → assistant full content with tool_use IDs → application executes → user content containing all tool_result blocks with matching tool_use_id values → next API request.

Include explicit exclusion conditions in descriptions of overlapping tools.

## MCP vs manually defined tools

| Approach | Decision rule |
|---|---|
| MCP | Reuse a maintained server if it covers the required operations. Check service/API compatibility. |
| Manual schemas | Use when no suitable server exists or specialized operations/descriptions are needed. |
| Both | Reuse existing integrations and add specialized tools where needed. |

The course distinguishes remote MCP servers supported by the Claude API MCP Connector from local stdio servers, which require a compatible local MCP client (e.g. Claude Desktop or Claude Code). A custom application may also implement its own MCP client. Direct API connector access is not the same as a local client connection.

Tool allowlisting/denylisting via MCPToolset narrows the available tool set; description tuning improves selection among available tools. These are separate levers. Narrowing tool availability can reduce context overhead, but does not make the remaining tool definitions free. Confirm current connector configuration and supported description customization at final review.

## Exam traps

- Preserve the full assistant content, not just tool calls.
- tool_result is a user-role message generated by the application.
- tool_use_id is a correlation ID from Claude.
- A request for multiple calls is not the same as actual concurrent execution.
- Required parameters should not be used to manufacture missing information.

Source: learner-provided M2 Tool Schemas and MCP decision tables; original summaries and tutoring examples. Official documentation to verify at review: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
