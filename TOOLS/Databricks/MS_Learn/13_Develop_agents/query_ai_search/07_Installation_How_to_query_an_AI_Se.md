---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/07_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index - Pagination

[← Installation + How to query an AI Search index - Log query payloads (Beta)](<06_Installation_How_to_query_an_AI_Se.md>) · [Installation + How to query an AI Search index - Use filters on queries →](<08_Installation_How_to_query_an_AI_Se.md>) · section 7/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a query requests more than 1,000 results, the results are automatically returned in pages of up to 1,000. The maximum number of results that a single query can return across all pages is 10,000. Both standard and storage-optimized endpoints support pagination.

Pagination works with all query types.

#### Python SDK

The Python SDK handles pagination transparently. When you set `num_results` to a value greater than 1,000, the SDK automatically retrieves all pages and returns the complete result set. No additional code is required.

```python
# The SDK automatically paginates and returns all 5000 results
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    num_results=5000
)
```

#### REST API

When you use the REST API directly, you must handle pagination manually. If more results are available, the response includes a `next_page_token` field. To retrieve the next page of results, pass this token to the query-next-page endpoint.

See the REST API reference documentation: [POST /api/2.0/vector-search/indexes/{index\_name}/query-next-page](https://docs.databricks.com/api/workspace/vectorsearchindexes/querynextpage).

```sh
export TOKEN=...
export INDEX_NAME=...
export WORKSPACE_URL=https://...

# Initial query - if num_results exceeds 1000, the response includes next_page_token
curl -X GET -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" \
  --url $WORKSPACE_URL/api/2.0/vector-search/indexes/$INDEX_NAME/query \
  --data '{"num_results": 5000, "query_text": "...", "columns": ["id", "text"]}'

# Use next_page_token from the response to get the next page
curl -X GET -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" \
  --url $WORKSPACE_URL/api/2.0/vector-search/indexes/$INDEX_NAME/query-next-page \
  --data '{"page_token": "<next_page_token from previous response>"}'
```

Continue calling the query-next-page endpoint with the `next_page_token` from each response until the token is empty or absent, which indicates that all results have been returned.
