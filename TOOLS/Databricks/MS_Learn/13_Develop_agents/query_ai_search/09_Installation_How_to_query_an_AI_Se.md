---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/09_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index - Search selected text columns, sort results, and return aggregations (Beta)

[← Installation + How to query an AI Search index - Use filters on queries](<08_Installation_How_to_query_an_AI_Se.md>) · [Installation + How to query an AI Search index - Use the reranker in a query →](<10_Installation_How_to_query_an_AI_Se.md>) · section 9/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The options for searching selected text columns, sorting, and returning aggregations are part of the **Vector Search: Full-Text Search** beta. To use `query_columns`, `sort_columns`, or `facets`, enable **Vector Search: Full-Text Search** in **Previews**. Contact your account team or see [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>) to enable previews.

Use these options to search selected text fields, apply an explicit result order, or return aggregations for matching results.

These options are supported for full-text and hybrid queries. They are not supported for ANN queries.

**Search selected text columns**

Use `query_columns` to search only the specified text columns. If you omit it, the query searches all text columns.

```python
query_columns=["title", "text"]
```

**Sort results**

Use `sort_columns` to order results by column values instead of the default relevance order. Entries use the format `"<column> ASC"` or `"<column> DESC"`.

```python
sort_columns=["rating DESC", "publication_year DESC"]
```

**Return aggregations**

Use `facets` to return aggregate counts for matching results.

Value facets count matching results by distinct values in a column, such as language or category. `TOP` limits how many values are returned, and defaults to 10 if omitted.

```python
facets=["language TOP 5"]
```

Example response:

```json
{
  "facet_result": {
    "facet_array": [
      ["language", "en", 28],
      ["language", "el", 14]
    ]
  }
}
```

Numeric buckets count matching results that fall into specified numeric ranges, such as publication years or prices. Bucket bounds are inclusive.

```python
facets=["publication_year BUCKETS [[1900,1949],[1950,1999],[2000,2025]]"]
```

Example response:

```json
{
  "facet_result": {
    "facet_array": [
      ["publication_year", "[1900,1949]", 8],
      ["publication_year", "[1950,1999]", 14],
      ["publication_year", "[2000,2025]", 20]
    ]
  }
}
```

For full-text queries, AI Search computes aggregations over all results that match the query and filters, not only the rows returned in the response. For hybrid queries, AI Search applies sorting and aggregations to the bounded candidate set that hybrid search produces, not to every row in the index.

For REST API request fields and response schema, see [POST /api/2.0/vector-search/indexes/{index\_name}/query](https://docs.databricks.com/api/workspace/vectorsearchindexes/queryindex).
