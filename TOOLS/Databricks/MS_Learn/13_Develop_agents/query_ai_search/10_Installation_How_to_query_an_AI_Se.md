---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/10_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index - Use the reranker in a query

[← Installation + How to query an AI Search index - Search selected text columns, sort results, and return aggregations (Beta)](<09_Installation_How_to_query_an_AI_Se.md>) · [Installation + How to query an AI Search index - Filter-only queries and point lookups →](<11_Installation_How_to_query_an_AI_Se.md>) · section 10/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent performance depends on retrieving the most relevant information for a query. Reranking is a technique that improves retrieval quality by evaluating the retrieved documents to identify the ones that are semantically most relevant. Databricks has developed a research-based compound AI system to identify these documents. You can also specify columns containing metadata that you want the reranker to use for additional context as it assesses each document's relevance.

Reranking incurs a small latency delay but can significantly improve retrieval quality and agent performance. Databricks recommends trying out reranking for any RAG agent use case.

The AI Search reranker is a [Databricks Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that uses [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos) to manage data residency. Customers outside the US, EU, and Australia and New Zealand might need to [enable cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing) to use the reranker.

The examples in this section show how to use the AI Search reranker. When you use the reranker, you set the columns to return (`columns`) and the metadata columns to use for reranking (`columns_to_rerank`) separately. `num_results` is the final number of results to return. This does not affect the number of results used for reranking.

The query debug message includes information about how long the reranking step took. For example:

```bash
'debug_info': {'response_time': 693.0, 'ann_time': 29.0, 'reranker_time': 619.0}
```

If the reranker call fails, that information is included in the debug message:

```bash
'debug_info': {'response_time': 587.0, 'ann_time': 331.0, 'reranker_time': 246.0, 'warnings': [{'status_code': 'RERANKER_TEMPORARILY_UNAVAILABLE', 'message': 'The reranker is temporarily unavailable. Results returned have not been processed by the reranker. Please try again later for reranked results.'}]}
```

Note

The order that columns are listed in `columns_to_rerank` is important. The reranking calculation takes the columns in the order they are listed, and considers only the first 2000 characters it finds.

#### Python SDK

```python
# Install the most recent version.
# Databricks SDK version 0.57 or above is required to use the reranker.
%pip install databricks-ai-search --force-reinstall
dbutils.library.restartPython()
```

```python
from databricks.ai_search.reranker import DatabricksReranker

results = index.similarity_search(
    query_text = "How to create an AI Search index",
    columns = ["id", "text", "parent_doc_summary", "date"],
    num_results = 10,
    query_type = "hybrid",
    reranker=DatabricksReranker(columns_to_rerank=["text", "parent_doc_summary", "other_column"])
    )
```

#### REST API

To ensure that you get latency information, set `debug_level` to at least 1.

```bash
export TOKEN=...
export INDEX_NAME=...
export WORKSPACE_URL=https://...

curl -X GET -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" --url $WORKSPACE_URL/api/2.0/vector-search/indexes/$INDEX_NAME/query --data '{"num_results": 10, "query_text": "How to create an AI Search index", "columns": ["id", "text", "parent_doc_summary", "date"], "reranker": {"model": "databricks_reranker",
             "parameters": {
               "columns_to_rerank":
                 ["text", "parent_doc_summary"]
              }
             },
"debug_level": 1}'
```
