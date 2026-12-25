# MCP Servers

Draft; supplied lesson summary. MCP separates reusable integrations from individual applications. Direct tool wiring can be simpler for one-off work.

| Primitive | Purpose |
|---|---|
| Tool | Model-callable operation |
| Resource | Read-only data at URI; direct or templated address; client fetches/injects where supported |
| Prompt | Named reusable instruction template |

## Transport and scope

stdio: local subprocess; HTTP: network-accessible server; SSE: legacy transport. Course supplied only full SSE tab.

| Scope | Availability | Location |
|---|---|---|
| Local | Current user/project | ~/.claude.json per-project |
| User | Current user, all projects | Personal settings |
| Project | Shared repository config | .mcp.json root |
| Enterprise | Centrally managed | Admin configuration |

Transport and scope are separate decisions. Course contradicts itself about sharing stdio: a project-scoped launch configuration can be shared, with each teammate running a local subprocess and installing prerequisites; this is not sharing one running process. Verify official docs.

## Permission, visibility and secrets

Tool permission identifier mcp__server__tool; specific deny overrides broader allow. API connector mcp_toolset enabled controls exposure, not execution permission. These are distinct runtime controls. Verify syntax and beta requirements.

Course examples: GitHub remote HTTP with PAT via Bearer header/environment variable; Linear remote HTTP with OAuth browser flow. These examples do not exhaust supported auth methods. Never commit inline secrets; revoke/rotate leaked credentials and investigate history. Deferred tool discovery avoids loading all schemas upfront; course describes opt-in threshold around 10% of context. Verify current settings.

## Prompt caching

Stable prefix in order tools → system → messages; cache_control type ephemeral marks breakpoint including preceding content. Identical prefix required for intended hit. Course: up to four breakpoints, five-minute default TTL refreshed on read, optional 1h, minimum threshold model-dependent (example 1,024). Verify current caching options, limits and pricing. Caching reduces repeated processing cost/latency, not context size.

## Retrieval

Indexed RAG: chunk, embed, store and retrieve similar chunks; maintain index freshness. Agentic search: iterative model-directed live search; may cost more tokens/time, avoids requiring a prebuilt index. Bounded retrieved input can keep context cost stable as corpus grows, not guaranteed overall cost. Failure points: chunks too small/large, semantic match misses exact IDs (consider lexical/hybrid), correct chunks omitted from prompt. Organize sources with descriptive names.

References: https://code.claude.com/docs/en/mcp ; https://platform.claude.com/docs/en/build-with-claude/prompt-caching
