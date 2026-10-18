---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/structured_retrieval_tools/03_Run_SQL_with_the_Databricks_SQL_MC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to structured data - Run SQL with the Databricks SQL MCP

[← Query a specific Genie Agent from Python](<02_Query_a_specific_Genie_Agent_from.md>) · [Run a predefined query with a Unity Catalog function →](<04_Run_a_predefined_query_with_a_Unit.md>) · section 3/4 of [Connect agents to structured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Connect Python agents to structured data with Genie One, a specific Genie Agent, Databricks SQL, or Unity Catalog functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the [Databricks SQL MCP](<../../12_Unity_Gateway/databricks_sql.md>) when your agent needs to write and run SQL against your Unity Catalog tables.

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

Follow [Use MCP tools in a Python agent](<../use_mcp_tools/_index.md>) and set `server_url` to:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.dbsql
```

Replace `<workspace-hostname>` with your workspace hostname. Ask the agent to run `SELECT 1 AS result` and confirm that it calls the tool and returns `1`.

For coding agents, use your [agent's setup guide](<../../12_Unity_Gateway/coding_agent_supported_agents.md#connect-your-agent>). For warehouse selection and SQL-specific options, see the [Databricks SQL MCP reference](<../../12_Unity_Gateway/databricks_sql.md>).
