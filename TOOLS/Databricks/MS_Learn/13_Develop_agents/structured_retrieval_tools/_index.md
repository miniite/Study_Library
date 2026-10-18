---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/structured_retrieval_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to structured data

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Python agents to structured data with Genie One, a specific Genie Agent, Databricks SQL, or Unity Catalog functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Choose a tool based on the data your agent needs and who writes the query:

| Your agent needs to | Use |
| --- | --- |
| Answer business questions across the workspace | [Genie One MCP](#genie-one) |
| Query one curated Genie Agent from Python | [AI Bridge tools](#genie-python) |
| Write and run SQL | [Databricks SQL MCP](#databricks-sql-mcp) |
| Run a predefined query with parameters | [Unity Catalog function tools](#sql-function-tool) |

## Sections (read in order)

1. [Query data with Genie One](<01_Query_data_with_Genie_One.md>)
2. [Query a specific Genie Agent from Python](<02_Query_a_specific_Genie_Agent_from.md>)
3. [Run SQL with the Databricks SQL MCP](<03_Run_SQL_with_the_Databricks_SQL_MC.md>)
4. [Run a predefined query with a Unity Catalog function](<04_Run_a_predefined_query_with_a_Unit.md>)
