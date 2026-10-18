---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/built_in_mcp_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks-provided MCPs

**Learn page, split into 3 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Choose a Databricks-provided MCP for data or external services, connect your agent, and find legacy workspace endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides MCPs in the `system.ai` schema for data and external services. Choose an MCP below, then [connect your agent](#connect-your-agent). You don't need to host or register a server.

Each MCP is a [Unity Catalog securable](<../../27_Unity_Catalog/securable_objects/09_Service.md#service>) invoked through [Unity Gateway](<../../28_AI_governance/ai_gateway.md>). You can govern who invokes them with [grants](<../govern_mcp_service/_index.md>) and govern individual calls with [policies](<../govern_mcp_service/_index.md>).

## Sections (read in order)

1. [MCP server URL + Databricks data and tools](<01_MCP_server_URL_Databricks_data_and.md>)
2. [External services](<02_External_services.md>)
3. [Legacy workspace endpoints](<03_Legacy_workspace_endpoints.md>)
