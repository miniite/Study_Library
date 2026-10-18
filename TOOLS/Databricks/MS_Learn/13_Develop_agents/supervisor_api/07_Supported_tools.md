---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api/07_Supported_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated) - Supported tools

[← Background mode](<06_Background_mode.md>) · [Supported parameters →](<08_Supported_parameters.md>) · section 7/8 of [Supervisor API (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You define tools in the `tools` array of your request. Every tool object shares three top-level fields:

- `type` (string, required): The discriminator that selects the tool type.
- `name` (string, optional): Display name shown to the model.
- `description` (string, optional): Hint to the model about when to call this tool.

In addition, every tool object carries a nested configuration object whose key matches the `type` value. The table below documents the nested configuration for each supported tool type.

| Tool type | Example | Scope |
| --- | --- | --- |
| [`genie_space`](<../../11_Genie/genie_agents.md>) | `{`  `"type": "genie_space",`  `"name": "Customer reviews",`  `"genie_space": {`  `"space_id": "<id>"`  `}` `}` | `genie` |
| [`dashboard`](<../../16_Business_intelligence/dashboards.md>) | `{`  `"type": "dashboard",`  `"name": "Sales dashboard",`  `"dashboard": {`  `"dashboard_id": "<id>"`  `}` `}` | `dashboards` |
| [`uc_function`](<../create_custom_tool/_index.md>) | `{`  `"type": "uc_function",`  `"name": "Flag urgent review",`  `"uc_function": {`  `"name": "<catalog>.<schema>.<function>"`  `}` `}` | `unity-catalog` |
| [`table`](<../../21_Tables/tables.md>) | `{`  `"type": "table",`  `"name": "Customer reviews",`  `"table": {`  `"name": "<catalog>.<schema>.<table_name>"`  `}` `}` | `unity-catalog` |
| [`knowledge_assistant`](<../knowledge_assistant/_index.md>) | `{`  `"type": "knowledge_assistant",`  `"name": "Internal docs",`  `"knowledge_assistant": {`  `"knowledge_assistant_id": "<id>"`  `}` `}` | `model-serving` |
| `serving_endpoint` | `{`  `"type": "serving_endpoint",`  `"name": "Custom agent",`  `"serving_endpoint": {`  `"name": "<endpoint-name>"`  `}` `}` | `model-serving` |
| [`databricks_web_search`](<../../12_Unity_Gateway/web_search.md>) | `{`  `"type": "databricks_web_search",`  `"name": "Web search",`  `"web_search": {}` `}` | `model-serving` |
| [`vector_search_index`](<../ai_search/_index.md>) | `{`  `"type": "vector_search_index",`  `"name": "Product docs",`  `"vector_search_index": {`  `"name": "<catalog>.<schema>.<index>",`  `"columns": ["title", "content"]`  `}` `}` | `vector-search` |
| [`volume`](<../../06_Data_guides/volumes/_index.md>) | `{`  `"type": "volume",`  `"volume": {`  `"name": "<catalog>.<schema>.<volume>",`  `"description": "Searches files in a Unity Catalog volume"`  `}` `}` | `unity-catalog` |
| [`app`](<../../19_Apps/databricks_apps.md>) | `{`  `"type": "app",`  `"name": "Support agent",`  `"app": {`  `"name": "<app-name>"`  `}` `}` | `apps` |
| [`uc_connection`](<../../12_Unity_Gateway/register_mcp_service.md>) | `{`  `"type": "uc_connection",`  `"name": "GitHub",`  `"uc_connection": {`  `"name": "system_ai_agent_github_mcp"`  `}` `}` | `unity-catalog` |
| [`uc_mcp`](<../../12_Unity_Gateway/register_mcp_service.md>) | `{`  `"type": "uc_mcp",`  `"name": "Slack",`  `"uc_mcp": {`  `"name": "<catalog>.<schema>.<mcp_service>"`  `}` `}` | `ai-gateway` |
| [`function`](#step-4-optional-add-a-client-side-function-tool) | `{`  `"type": "function",`  `"name": "get_weather",`  `"description": "Get the current weather for a location.",`  `"parameters": {`  `"type": "object",`  `"properties": { "location": { "type": "string" } },`  `"required": ["location"]`  `}` `}` | None |

For `serving_endpoint`, only ResponseAgent, ChatCompletions, and ChatAgent endpoints are supported.

For `app`, only MCP apps (with the `mcp-` prefix) and custom ResponseAgent apps (with the `agent-` prefix) are supported.

For `uc_connection`, use the connection name you've created for an [external MCP server](<../../12_Unity_Gateway/register_mcp_service.md>), or a `system_ai_agent_*` system-managed connector (see [Step 3 (Optional): Connect to third party services with system managed connections](#step-3-optional-connect-to-third-party-services-with-system-managed-connections)). [Custom MCP servers](<../../12_Unity_Gateway/custom_mcp.md>) on Apps are not supported.

### Code execution

When a request needs computation, the Supervisor runs model-generated code in a sandboxed serverless compute session to analyze data, transform files, or run calculations. It supports Python (default), SQL, and shell commands. The Supervisor writes and runs the code itself when needed, so you don't enable, configure, or supply the code.

Code execution runs in a locked-down sandbox with:

- **No internet access.** It blocks all outbound network egress regardless of your workspace's network policy, so code running in the sandbox can't reach external endpoints.
- **Scoped Azure Databricks access only.** It has no data access of its own. It can read the Unity Catalog tables you declare with the [`table`](<../../21_Tables/tables.md>) tool in the same request.
