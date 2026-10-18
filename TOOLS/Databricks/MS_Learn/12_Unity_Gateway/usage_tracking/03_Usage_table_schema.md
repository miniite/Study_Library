---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/usage_tracking/03_Usage_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model usage - Usage table schema

[← Built-in usage dashboard](<02_Built_in_usage_dashboard.md>) · [Nested column schemas →](<04_Nested_column_schemas.md>) · section 3/5 of [Track model usage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to monitor model usage for Unity Gateway services using the usage tracking system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `system.ai_gateway.usage` table has the following schema:

| Column name | Type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | STRING | The account ID. | `11d77e21-5e05-4196-af72-423257f74974` |
| `workspace_id` | STRING | The workspace ID. | `1653573648247579` |
| `request_id` | STRING | A unique identifier for the request. | `b4a47a30-0e18-4ae3-9a7f-29bcb07e0f00` |
| `invocation_id` | STRING | A unique identifier for each individual inference call. Multiple invocations can share the same `request_id`, such as guardrail checks or multi-turn agent calls. Use `invocation_id` to distinguish them. | `c0a8012e-9f3b-4d21-8a7e-1b2c3d4e5f60` |
| `schema_version` | INTEGER | The schema version of the usage record. | `1` |
| `service_type` | STRING | The type of service that generated the usage record. Values are `MODEL_SERVICE`, `MCP_SERVICE`, and `MODEL_PROVIDER_SERVICE`. | `MODEL_SERVICE` |
| `service_id` | STRING | The ID of the Model Service, MCP Service, or Model Provider Service. | `43addf89-d802-3ca2-bd54-fe4d2a60d58a` |
| `service_name` | STRING | The Unity Catalog fully qualified name of the service. | `main.default.github_tools` |
| `service_tags` | MAP | Resource tags applied to the Unity Catalog securable at creation or update time. They apply to all requests to the service and are useful for categorizing usage by team, cost center, or project. | `{"team": "engineering"}` |
| `endpoint_id` | STRING | The unique ID of the Unity Gateway model service. | `43addf89-d802-3ca2-bd54-fe4d2a60d58a` |
| `endpoint_name` | STRING | The name of the Unity Gateway model service. | `system.ai.gpt-5-2` |
| `endpoint_tags` | MAP | Tags configured on the model service at creation or update time. They apply to all requests to the model service and are useful for categorizing services by team, cost center, or project. | `{"team": "engineering"}` |
| `endpoint_metadata` | STRUCT | Model service metadata including `creator`, `creation_time`, `last_updated_time`, `destinations`, `inference_table`, and `fallbacks`. | `{"creator": "user.name@email.com", "creation_time": "2026-01-06T12:00:00.000Z", ...}` |
| `event_time` | TIMESTAMP | The timestamp when the request was received. | `2026-01-20T19:48:08.000+00:00` |
| `latency_ms` | LONG | The total latency in milliseconds. | `300` |
| `time_to_first_byte_ms` | LONG | The time to first byte in milliseconds. | `300` |
| `destination_type` | STRING | The type of destination (for example, external model or foundation model). | `PAY_PER_TOKEN_FOUNDATION_MODEL` |
| `destination_name` | STRING | The name of the destination model or provider. | `system.ai.gpt-5-2` |
| `destination_id` | STRING | The unique ID of the destination. | `507e7456151b3cc89e05ff48161efb87` |
| `destination_model` | STRING | The specific model used for the request. | `GPT-5.2` |
| `requester` | STRING | The ID of the user or service principal that made the request. | `user.name@email.com` |
| `requester_type` | STRING | The type of requester (user, service principal, or user group). | `USER` |
| `ip_address` | STRING | The IP address of the requester. | `1.2.3.4` |
| `url` | STRING | The URL of the request. | `https://<workspace-url>/ai-gateway/mlflow/v1/chat/completions` |
| `user_agent` | STRING | The user agent of the requester. | `OpenAI/Python 2.13.0` |
| `api_type` | STRING | The type of API call (for example, chat, completions, or embeddings). | `mlflow/v1/chat/completions` |
| `request_tags` | MAP | User-provided tags sent with individual requests using the `Databricks-Ai-Gateway-Request-Tags` HTTP header. Use request tags to attribute usage to specific projects, teams, environments, or end users. See [Tag requests for usage tracking](#tag-requests-and-endpoints) and [Request tagging](<../request_tagging.md>). | `{"project": "chatbot", "team": "ml-platform"}` |
| `invocation_metadata` | STRUCT | Information about where the request originated, the service tier reported by the model provider, and whether the request used a Claude subscription. | `{"source": "EXTERNAL_CLIENT", "service_tier": "priority", "relayed": false}` |
| `input_tokens` | LONG | The number of input tokens. | `100` |
| `output_tokens` | LONG | The number of output tokens. | `100` |
| `total_tokens` | LONG | The total number of tokens (input + output). | `200` |
| `token_details` | STRUCT | Detailed token and tool usage breakdown, including `cache_read_input_tokens`, `cache_creation_input_tokens`, `output_reasoning_tokens`, `cache_creation_5m_input_tokens`, `cache_creation_1h_input_tokens`, `file_search_count`, and `num_web_search_queries`. | `{"cache_read_input_tokens": 100, ...}` |
| `response_content_type` | STRING | The content type of the response. | `application/json` |
| `status_code` | INT | The HTTP status code of the response. | `200` |
| `routing_information` | STRUCT | Routing details for [fallback](<../configure_traffic_splitting.md#fallbacks>) attempts. Contains an `attempts` array with `priority`, `action`, `destination`, `destination_id`, `status_code`, `error_code`, `latency_ms`, `start_time`, and `end_time` for each model tried during the request. | `{"attempts": [{"priority": "1", ...}]}` |
| `mcp_metadata` | STRUCT | Details of a request to an MCP service, including the tool invoked, the server type, and the JSON-RPC operation. Populated for `MCP_SERVICE` rows. | `{"tool_name": "echo", "server_type": "EXTERNAL", "json_rpc_method": "tools/call"}` |
| `session_metadata` | STRUCT | Session and client context, including session and subagent IDs, coding agent name and version, client interface, reasoning effort, and smart-routing recipe. Use these fields to group related requests and analyze usage by agent or session. | `{"coding_agent": "claude-code", "agent_version": "2.1.282", "reasoning_effort": "high", ...}` |
| `auth_mode` | STRING | The Databricks credential type used to authenticate the request: a personal access token (`PAT`) or an OAuth token (`OAUTH`). | `OAUTH` |
