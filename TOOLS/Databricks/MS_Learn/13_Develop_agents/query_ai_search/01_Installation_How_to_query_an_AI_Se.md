---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/01_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index

[← overview](<_index.md>) · [Installation + How to query an AI Search index - Python SDK standard endpoint →](<02_Installation_How_to_query_an_AI_Se.md>) · section 1/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Installation

To use the AI Search SDK, you must install it in your notebook. Use the following code to install the package:

```
%pip install databricks-ai-search
dbutils.library.restartPython()
```

Then use the following command to import `AISearchClient`:

```
from databricks.ai_search.client import AISearchClient
```

For information about authentication, see [Data protection and authentication](<../ai_search/_index.md>).

You can only query the AI Search index using the Python SDK, the REST API, or the SQL `vector_search()` AI function.

Note

If the user querying the index is not the owner of the AI Search index, the user must have the following UC privileges:

- USE CATALOG on the catalog that contains the AI Search index.
- USE SCHEMA on the schema that contains the AI Search index.
- SELECT on the AI Search index.

The default query type is `ann` (approximate nearest neighbor). For details about the different retrieval algorithms, see [Retrieval algorithms](#retrieval).

- To perform a hybrid keyword-similarity search, set the parameter `query_type` to `hybrid`. By default, hybrid search includes all text metadata columns and returns a maximum of 200 results.
- To use the reranker in a query, see [Use the reranker in a query](#rerank).

Important

Full-text search is available as a beta feature. To perform a full-text search, set the parameter `query_type` to `FULL_TEXT`. With full-text search, you can retrieve up to 10,000 results based on keyword matching without using vector embeddings. Full-text queries are supported on both standard and storage-optimized endpoints. On storage-optimized endpoints, you can also create a dedicated full-text search index without embeddings. See [Create a full-text search index (Beta)](<../create_ai_search/_index.md>). To search selected text columns, sort results, or return aggregate counts for full-text and hybrid queries, see [Search selected text columns, sort results, and return aggregations (Beta)](#search-sort-facet-results).

For a full-text query, `manifest.total_hit_count` reports the number of matching documents independently of `num_results`. Counts of 10,000 or fewer are exact. For a larger match set, AI Search might report a lower bound.

The `manifest.total_hit_count_lower_bound` field indicates how to interpret the count. A value of `false` means that `total_hit_count` is exact. A value of `true` means that it is a lower bound.
