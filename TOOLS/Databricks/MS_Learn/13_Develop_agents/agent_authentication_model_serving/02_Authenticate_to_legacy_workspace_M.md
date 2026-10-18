---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication_model_serving/02_Authenticate_to_legacy_workspace_M"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents (Model Serving) - Authenticate to legacy workspace MCP endpoints

[← Authentication methods](<01_Authentication_methods.md>) · [Automatic authentication passthrough →](<03_Automatic_authentication_passthrou.md>) · section 2/5 of [Authentication for agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about authentication methods for agents accessing Databricks and external resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To authenticate to [legacy workspace MCP endpoints](<../../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>), specify all the resources your agent needs at logging time.

For example, if your agent uses the MCP server URLs listed below, you must specify all AI Search indexes in the `prod.customer_support` and `prod.billing` schemas. You must also specify all Unity Catalog functions in `prod.billing`:

- `https://<your-workspace-hostname>/api/2.0/mcp/ai-search/prod/customer_support`
- `https://<your-workspace-hostname>/api/2.0/mcp/ai-search/prod/billing`
- `https://<your-workspace-hostname>/api/2.0/mcp/functions/prod/billing`

To simplify the process of identifying all dependent resources for [legacy workspace MCP endpoints](<../../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>), use the `databricks-mcp` PyPI package `databricks_mcp.DatabricksMCPClient().get_databricks_resources(<server_url>)` to retrieve resources needed by the endpoint.

If your agent queries a custom MCP server hosted on a [Databricks app](<../../19_Apps/databricks_apps.md>), you can configure authorization by explicitly including the server as a resource when logging your model.
