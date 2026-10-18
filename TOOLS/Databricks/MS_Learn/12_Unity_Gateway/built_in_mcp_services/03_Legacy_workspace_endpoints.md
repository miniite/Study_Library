---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks-provided MCPs - Legacy workspace endpoints

[← External services](<02_External_services.md>) · [overview ↑](<_index.md>) · section 3/3 of [Databricks-provided MCPs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Choose a Databricks-provided MCP for data or external services, connect your agent, and find legacy workspace endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Existing integrations can continue to use these workspace MCP endpoints. For new Genie One and Databricks SQL connections, use the `system.ai` MCPs listed above.

Note

Legacy workspace endpoints bypass Unity Gateway. Their calls do not appear in Unity Gateway tracing tables, and they do not support MCP-level Unity Catalog grants, policies, or guardrails. Access is controlled by permissions on the underlying resources, such as tables, functions, indexes, and SQL warehouses.

For these legacy URLs, a workspace administrator must enable **Managed MCP Servers** on the workspace [Previews page](<../../25_Administration/manage_previews.md#workspace>). See each server's page for its release status.

Use the full server URL below in your MCP client. When using OAuth, request the listed scope.

| Server | Server URL | OAuth scope |
| --- | --- | --- |
| [AI Search](<../ai_search.md>) | `https://<workspace-hostname>/api/2.0/mcp/ai-search/{catalog}/{schema}/{index_name}` | `ai-search` |
| [Databricks SQL](<../databricks_sql.md>) | `https://<workspace-hostname>/api/2.0/mcp/sql` | `sql` |
| [Unity Catalog functions](<../uc_functions.md>) | `https://<workspace-hostname>/api/2.0/mcp/functions/{catalog}/{schema}/{function_name}` | `unity-catalog` |

Replace the placeholders with values from your workspace:

- **Workspace hostname:** Open your workspace and copy the hostname from the browser address bar, without `https://`, the path, or query parameters. See [Find your workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>).
- **Catalog, schema, and index or function name:** Open **Catalog** and find the index or function. Use the parts of its full name in the URL. For example, `main.tools.lookup_customer` becomes `main/tools/lookup_customer`.

### Recommended paths for new agents

The SDK and toolkit options below are for Python agents. For native tools in [coding agents](<../coding_agent_supported_agents.md#connect-your-agent>), use an MCP connection.

| Legacy MCP or tool | Recommended approach | What it does |
| --- | --- | --- |
| [Databricks SQL MCP](<../databricks_sql.md>) | [Databricks SQL MCP (`system.ai.dbsql`)](<../databricks_sql.md>) | Runs SQL through Unity Gateway. |
| [AI Search MCP](<../ai_search.md>) | [AI Bridge retriever tools](<../../13_Develop_agents/unstructured_retrieval_tools/_index.md>) | Queries your AI Search indexes directly from Python. |
| [Unity Catalog functions MCP](<../uc_functions.md>) | [`UCFunctionToolkit`](<../../13_Develop_agents/create_custom_tool/_index.md>) | Calls your registered functions directly from Python. |
| [Code interpreter (`system.ai.python_exec`)](<../../13_Develop_agents/code_interpreter_tools.md#add-code-interpreter-agent>) through the functions MCP | [`system.ai.sandbox`](<../../13_Develop_agents/code_interpreter_tools.md#sandbox-mcp>) (Unity Gateway Beta) | Runs Python, SQL, or shell code through MCP. |

For the `system.ai` MCPs, use the [Unity Gateway URL](#server-url) and the `ai-gateway` OAuth scope. Review the MCP's [access requirements](<../govern_mcp_service/_index.md>) before switching.

### Workspace endpoint pricing

- Unity Catalog functions use [serverless general compute pricing](https://www.databricks.com/product/pricing/datascience-ml).
- Databricks SQL uses [Databricks SQL pricing](https://www.databricks.com/product/pricing/databricks-sql).
- AI Search indexes use [AI Search pricing](https://www.databricks.com/product/pricing/vector-search).
