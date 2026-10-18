---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_ai_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create AI Search endpoints and indexes

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search)

<!-- explainer:start -->
> **From Microsoft Learn** - Create Databricks AI Search endpoints and indexes using the UI, Python SDK, or REST API, and configure an endpoint to serve the embedding model of your choice.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use AI Search indexes for real-time similarity searches over a source table. AI Search endpoints serve these indexes for querying. Supported source types include Delta Lake tables, streaming tables, or managed tables using [Iceberg v3](<../../21_Tables/iceberg_v3.md>) or above. This page describes how to create both. For an introduction to AI Search, see [Databricks AI Search](<../ai_search/_index.md>).

You can create and manage AI Search components, like an AI Search endpoint and AI Search indices, using the UI, the [Python SDK](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html), or the [REST API](https://docs.databricks.com/api/workspace/vectorsearchendpoints).

For example notebooks illustrating how to create and query AI Search endpoints, see [AI Search example notebooks](<../example_notebooks.md>). For reference information, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).

Databricks AI Search was formerly known as Databricks Vector Search.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create an AI Search endpoint](<02_Create_an_AI_Search_endpoint.md>)
3. [(Optional) Create and configure an endpoint to serve the embedding model](<03_Optional_Create_and_configure_an_e.md>)
4. [Create an AI Search index](<04_Create_an_AI_Search_index.md>)
5. [Update an AI Search index](<05_Update_an_AI_Search_index.md>)
