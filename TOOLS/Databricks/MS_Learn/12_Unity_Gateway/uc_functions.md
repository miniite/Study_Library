---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/uc_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/uc-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog functions MCP server (legacy)

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/uc-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Unity Catalog functions MCP server on Databricks to run custom Python and SQL functions registered in Unity Catalog as predefined tools for AI agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/uc-functions](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/uc-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Unity Catalog functions MCP server is a Azure Databricks [legacy workspace MCP endpoint](<built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>) that exposes the custom Python and SQL functions you register in Unity Catalog as predefined tools for agents to call, with access governed by Unity Catalog permissions. To create a function, see [Create agent tools using Unity Catalog functions](<../13_Develop_agents/create_custom_tool/_index.md>).

Tip

For new Python agents, use [`UCFunctionToolkit`](<../13_Develop_agents/create_custom_tool/_index.md>) to call registered functions directly.

The server also exposes the ready-to-use functions in the `system.ai` schema, such as the [code interpreter](<../13_Develop_agents/code_interpreter_tools.md>) (`system.ai.python_exec`), which lets an agent run Python code with no setup.

## Legacy endpoint

Use this URL for existing integrations with the workspace MCP endpoint.

| URL pattern | OAuth scope |
| --- | --- |
| `https://<workspace-hostname>/api/2.0/mcp/functions/{catalog}/{schema}/{function_name}` | `unity-catalog` |
