---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCPs

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/)

<!-- explainer:start -->
> **From Microsoft Learn** - Choose an MCP server, connect it to a coding agent or Python agent, and govern access through Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) lets your agent query data, search documents, and call external services. In your workspace, open **Unity Gateway** and select **MCPs** to find available servers or register your own.

![The MCPs tab in ai-gateway listing available MCP servers in the workspace.](<../_media/ai_gateway_mcp_tab_c9aed2_fe245d.png>)

## Choose an MCP

Use a Databricks-provided MCP, register an existing server, or build your own.

For business questions asked in natural language, Databricks recommends the [Genie One MCP server](<genie_mcp.md>). It grounds answers in Genie Ontology, your governed semantic layer. Use the [Databricks SQL MCP server](<databricks_sql.md>) for specific SQL queries, development, and data engineering.

| Path | Description |
| --- | --- |
| [Databricks-provided MCPs](<built_in_mcp_services/_index.md>) | Use Genie One, Databricks SQL, GitHub, Slack, and other tools without hosting a server. |
| [External MCP servers](<register_mcp_service.md>) | Add a self-hosted or third-party server through the MCPs UI, then share it with your team. |
| [Custom MCP servers](<custom_mcp.md>) | Build custom tools or turn an HTTP REST API into MCP tools with Databricks Apps templates. |

## Use an MCP in your agent

| Agent | Description |
| --- | --- |
| [Claude Code, Codex, or Cursor](<coding_agent_supported_agents.md#connect-your-agent>) | Add MCP tools to your coding agent. |
| [Your own Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>) | Discover tools and make your first tool call. |

## Govern access

Databricks-provided and registered MCPs use Unity Catalog permissions. Use Unity Gateway to control access, manage credentials, and monitor usage.

- [Govern an MCP](<govern_mcp_service/_index.md>): Share access, restrict tools, and apply policies.
- [Authentication and networking](<authentication_networking.md>): Configure sign-in and resolve connection issues.

## Related tools

- [Call REST APIs from agent code](<../13_Develop_agents/rest_api_proxy.md>).
- [Add skills](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/) that teach your coding agent Azure Databricks workflows.
