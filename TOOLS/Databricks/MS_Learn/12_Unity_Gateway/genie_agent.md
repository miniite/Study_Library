---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/genie_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agent MCP server

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-agent)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Genie Agent MCP server on Databricks to query a single Genie Agent with natural language and bring governed analytics into your AI agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Genie Agent MCP server lets an agent query a single [Genie Agent](<../11_Genie/genie_agents.md>) with natural language, without writing SQL. The agent sends a plain-language question, and Genie writes and runs the SQL against that agent's tables and returns the result, with Unity Catalog permissions enforced on every request.

Tip

To query a Genie Agent from Python without MCP, use [AI Bridge tool examples](<../13_Develop_agents/structured_retrieval_tools/_index.md>). For business questions across your workspace, use the [Genie One MCP (`system.ai.genie_one_mcp`)](<genie_mcp.md>).

A Genie Agent is a collection of up to 50 Unity Catalog tables, views, or metric views that Genie keeps in context, so the server is scoped to that curated data rather than your whole workspace.

| URL pattern | OAuth scope |
| --- | --- |
| `https://<workspace-hostname>/api/2.0/mcp/genie/{genie_space_id}` | `genie` |

To find the Genie space ID, open the Genie Agent and copy the space ID from its **Settings** tab.

Calls to this endpoint don't go through Unity Gateway, so access is controlled by permissions on the Genie Agent and its underlying data.

Genie Agent MCP calls use [Databricks SQL pricing](https://www.databricks.com/product/pricing/databricks-sql).

## Prerequisites

A workspace administrator must enable **Managed MCP Servers** on the workspace [Previews page](<../25_Administration/manage_previews.md#workspace>).

## Connect an agent

To connect an agent to a Genie Agent MCP server, create a Genie Agent, share it with the users or service principals that need access, and point your agent at the pre-configured MCP URL for the space. Follow [Use MCP tools in a Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>), setting `server_url` to the URL above.

To connect external clients such as Cursor or Claude Desktop, see [Supported coding agents](<coding_agent_supported_agents.md>).

## Limitations

- **Read-only.** The Genie Agent MCP server queries data; it doesn't write to your tables.
- **No conversation history.** The server invokes Genie as a tool, so it doesn't pass conversation history to the Genie API. To continue a conversation from Python, use [AI Bridge](<../13_Develop_agents/structured_retrieval_tools/_index.md>).
