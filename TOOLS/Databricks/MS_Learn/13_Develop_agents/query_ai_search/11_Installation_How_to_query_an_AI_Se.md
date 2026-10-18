---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/11_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index - Filter-only queries and point lookups

[← Installation + How to query an AI Search index - Use the reranker in a query](<10_Installation_How_to_query_an_AI_Se.md>) · [Retrieval algorithms →](<12_Retrieval_algorithms.md>) · section 11/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A filter-only query returns rows that match a filter without performing vector or keyword retrieval. Omit `query_text`, `query_vector`, and `query_type`, and specify `filters`. Filter-only queries support any indexed, filterable column on standard and storage-optimized endpoints.

The following examples return rows where `status` is `active`:

#### Standard endpoint

```python
results = index.similarity_search(
    columns=["id", "status"],
    filters={"status": "active"},
    num_results=100
)
```

#### Storage-optimized endpoint

```python
results = index.similarity_search(
    columns=["id", "status"],
    filters="status = 'active'",
    num_results=100
)
```

The `num_results` and pagination limits apply to filter-only queries. For a point lookup, filter on a primary key column.
