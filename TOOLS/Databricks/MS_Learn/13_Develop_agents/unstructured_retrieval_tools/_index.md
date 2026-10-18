---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agents often need to query unstructured data like document collections, knowledge bases, or text corpora to answer questions and provide context-aware responses.

For new Python agents, use [AI Bridge (recommended)](#ai-bridge) to query AI Search indexes directly. For existing MCP integrations, see the [legacy workspace endpoint](#managed-mcp). You can also connect to [external vector stores](#external-index-retriever) or read files from [Unity Catalog volumes](#uc-volume).

## Sections (read in order)

1. [Develop a retriever with AI Bridge (recommended)](<01_Develop_a_retriever_with_AI_Bridge.md>)
2. [Query a vector search index outside Databricks](<02_Query_a_vector_search_index_outsid.md>)
3. [Add tracing to a retriever tool](<03_Add_tracing_to_a_retriever_tool.md>)
4. [Read files from a Unity Catalog volume](<04_Read_files_from_a_Unity_Catalog_vo.md>)
5. [Query an AI Search index using MCP (legacy)](<05_Query_an_AI_Search_index_using_MCP.md>)
6. [Query Databricks AI Search using UC functions (deprecated)](<06_Query_Databricks_AI_Search_using_U.md>)
7. [Custom retriever schemas (legacy)](<07_Custom_retriever_schemas_legacy.md>)
