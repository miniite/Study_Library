---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/built_in_mcp_services/01_MCP_server_URL_Databricks_data_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks-provided MCPs - MCP server URL + Databricks data and tools

[← overview](<_index.md>) · [External services →](<02_External_services.md>) · section 1/3 of [Databricks-provided MCPs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Choose a Databricks-provided MCP for data or external services, connect your agent, and find legacy workspace endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## MCP server URL

For any `system.ai` MCP, use this URL:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/<mcp-name>
```

Replace `<workspace-hostname>` with [your workspace hostname](<../../05_Workspace_UI/workspace_details.md#workspace-url>) and `<mcp-name>` with the full name from the tables below, such as `system.ai.dbsql`.

Important

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

The Genie One MCP is generally available.

| MCP | Description |
| --- | --- |
| [`system.ai.genie_one_mcp`](<../genie_mcp.md>) | Recommended for natural-language analytics across your workspace. Answers questions with Genie One, grounded in Genie Ontology. |
| [`system.ai.dbsql`](<../databricks_sql.md>) | Runs specific SQL queries for development and data engineering on a SQL warehouse, using the caller's Unity Catalog and warehouse permissions. |
| [`system.ai.sandbox`](<../../13_Develop_agents/code_interpreter_tools.md#sandbox-mcp>) | Runs Python, SQL, or shell code in an isolated environment. |

### Choose between Genie One, Genie Agent, and Databricks SQL MCP servers

For analytics use cases, start with the Genie One MCP server. Genie resolves business terms, metric definitions, and table relationships through Genie Ontology, your governed semantic layer. This produces more accurate answers than an agent writing SQL directly against raw tables.

| MCP server | Use case |
| --- | --- |
| [Genie One MCP (`system.ai.genie_one_mcp`)](<../genie_mcp.md>) | Ask natural-language business questions across your whole workspace. |
| [Genie Agent MCP](<../genie_agent.md>) | Ask natural-language questions scoped to a single curated [Genie Agent](<../../11_Genie/genie_agents.md>), using the tables, instructions, and examples its authors configured. |
| [Databricks SQL MCP (`system.ai.dbsql`)](<../databricks_sql.md>) | Run a specific SQL query you already wrote, such as validating syntax or authoring a pipeline. |
