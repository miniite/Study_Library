---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/structured_retrieval_tools/01_Query_data_with_Genie_One"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to structured data - Query data with Genie One

[← overview](<_index.md>) · [Query a specific Genie Agent from Python →](<02_Query_a_specific_Genie_Agent_from.md>) · section 1/4 of [Connect agents to structured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Connect Python agents to structured data with Genie One, a specific Genie Agent, Databricks SQL, or Unity Catalog functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks recommends the [Genie One MCP](<../../12_Unity_Gateway/genie_mcp.md>) for agents that answer business questions across the workspace in natural language. It uses Genie Ontology to interpret business terms and queries your workspace data using the caller's permissions.

Follow [Use MCP tools in a Python agent](<../use_mcp_tools/_index.md>) and set `server_url` to the Genie One MCP URL:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.genie_one_mcp
```

Replace `<workspace-hostname>` with your workspace hostname. Then ask your agent a question about your data, such as "What were the top 10 customers by revenue last quarter?"

For Claude Code or Codex, install [Databricks AI Tools](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/) and use the [data discovery skill](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-data-discovery), which queries Genie One through the Databricks CLI.
