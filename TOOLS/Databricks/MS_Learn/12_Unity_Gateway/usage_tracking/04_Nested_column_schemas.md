---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/usage_tracking/04_Nested_column_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model usage - Nested column schemas

[← Usage table schema](<03_Usage_table_schema.md>) · [Tag requests for usage tracking →](<05_Tag_requests_for_usage_tracking.md>) · section 4/5 of [Track model usage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to monitor model usage for Unity Gateway services using the usage tracking system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following tables describe fields within nested `STRUCT` columns. Field availability depends on the service, model, and client used for the request.

### Invocation and token metadata

| Field path | Type | Description |
| --- | --- | --- |
| `invocation_metadata.source` | STRING | The application, service, or API that initiated the request. Use this field to attribute usage to its source. Values include `AI_PLAYGROUND`, `EXTERNAL_CLIENT`, `AI_QUERY`, `GUARDRAIL`, and `MANAGED_AGENT`. |
| `invocation_metadata.service_tier` | STRING | The service tier reported by the model provider in the inference response, such as `default` or `priority`. Use this field to compare usage across provider pricing tiers. |
| `invocation_metadata.relayed` | BOOLEAN | Whether the request was relayed to Anthropic using the caller's Claude subscription. |
| `token_details.cache_read_input_tokens` | LONG | The number of tokens read from the prompt cache. |
| `token_details.cache_creation_input_tokens` | LONG | The number of tokens written to the prompt cache. |
| `token_details.output_reasoning_tokens` | LONG | The number of reasoning tokens in the output. |
| `token_details.cache_creation_5m_input_tokens` | LONG | The number of input tokens written to the prompt cache with a 5-minute lifetime. |
| `token_details.cache_creation_1h_input_tokens` | LONG | The number of input tokens written to the prompt cache with a 1-hour lifetime. |
| `token_details.file_search_count` | LONG | The number of file search tool calls made as part of the request. |
| `token_details.num_web_search_queries` | LONG | The number of billable web search queries made as part of the request. |

### MCP service metadata

These fields are populated in `mcp_metadata` for `MCP_SERVICE` rows.

| Field path | Type | Description |
| --- | --- | --- |
| `mcp_metadata.tool_name` | STRING | The name of the tool invoked by an MCP `tools/call` request. Use this field to analyze usage of individual tools on a server. |
| `mcp_metadata.server_type` | STRING | The category of MCP server handling the request, such as `EXTERNAL` or `SYSTEM`. |
| `mcp_metadata.json_rpc_method` | STRING | The JSON-RPC operation requested by the client, such as `tools/call` to invoke a tool, `tools/list` to discover tools, or `initialize` to start a session. |

### Session metadata

The `session_metadata` fields help correlate requests within a session and distinguish coding agents, client interfaces, and request settings. Each field is populated when the corresponding information is available from the client or request.

| Field path | Type | Description |
| --- | --- | --- |
| `session_metadata.client_session_id` | STRING | The session ID provided by the client. Use it to group requests made during the same conversation or coding-agent session. |
| `session_metadata.client_subagent_id` | STRING | The subagent ID provided by the client. Use it with `client_session_id` to distinguish requests from subagents within a parent session. |
| `session_metadata.coding_agent` | STRING | The normalized name of the coding agent that sent the request, such as `claude-code` or `codex`. |
| `session_metadata.agent_version` | STRING | The coding agent's reported version. Use it with `coding_agent` to compare usage across agent releases. |
| `session_metadata.surface` | STRING | The client interface from which the coding agent sent the request, such as a command-line interface, IDE, or desktop application. |
| `session_metadata.reasoning_effort` | STRING | The reasoning effort specified in the request, such as `low`, `medium`, or `high`. Available values depend on the model and API. |
| `session_metadata.smart_router_name` | STRING | The name of the smart-routing recipe selected by the client. Use it to group usage by routing recipe. |
