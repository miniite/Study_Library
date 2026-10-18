---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index

**Learn page, split into 12 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search)

<!-- explainer:start -->
> **From Microsoft Learn** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can query an AI Search index with the Python SDK, the REST API, or the SQL `vector_search()` function. AI Search supports ANN, hybrid, and full-text query types, along with pagination, filters, and reranking to tune retrieval quality.

For example notebooks illustrating how to create and query AI Search endpoints and indexes, see [AI Search example notebooks](<../example_notebooks.md>). For reference information, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).

Databricks AI Search was formerly known as Databricks Vector Search.

## Sections (read in order)

1. [Installation + How to query an AI Search index](<01_Installation_How_to_query_an_AI_Se.md>)
2. [Installation + How to query an AI Search index - Python SDK standard endpoint](<02_Installation_How_to_query_an_AI_Se.md>)
3. [Installation + How to query an AI Search index - Python SDK storage-optimized endpoint](<03_Installation_How_to_query_an_AI_Se.md>)
4. [Installation + How to query an AI Search index - REST API](<04_Installation_How_to_query_an_AI_Se.md>)
5. [Installation + How to query an AI Search index - SQL](<05_Installation_How_to_query_an_AI_Se.md>)
6. [Installation + How to query an AI Search index - Log query payloads (Beta)](<06_Installation_How_to_query_an_AI_Se.md>)
7. [Installation + How to query an AI Search index - Pagination](<07_Installation_How_to_query_an_AI_Se.md>)
8. [Installation + How to query an AI Search index - Use filters on queries](<08_Installation_How_to_query_an_AI_Se.md>)
9. [Installation + How to query an AI Search index - Search selected text columns, sort results, and return aggregations (Beta)](<09_Installation_How_to_query_an_AI_Se.md>)
10. [Installation + How to query an AI Search index - Use the reranker in a query](<10_Installation_How_to_query_an_AI_Se.md>)
11. [Installation + How to query an AI Search index - Filter-only queries and point lookups](<11_Installation_How_to_query_an_AI_Se.md>)
12. [Retrieval algorithms](<12_Retrieval_algorithms.md>)
