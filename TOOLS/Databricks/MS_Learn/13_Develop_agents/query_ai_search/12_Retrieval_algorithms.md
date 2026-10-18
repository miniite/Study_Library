---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/12_Retrieval_algorithms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Retrieval algorithms

[← Installation + How to query an AI Search index - Filter-only queries and point lookups](<11_Installation_How_to_query_an_AI_Se.md>) · [overview ↑](<_index.md>) · section 12/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the different retrieval algorithms or query types and when each might be used. Use the `query_type` parameter to specify the retrieval algorithm to use. To automatically compare the performance of different algorithms for your index, see [Evaluate AI Search retrieval quality](<../retrieval_quality_eval/_index.md>).

| Strategy | How it works | Best for |
| --- | --- | --- |
| ANN (approximate nearest neighbor) | Searches using vector embeddings to find semantically similar documents. | Conceptual and semantic queries where meaning matters more than exact wording. |
| Full-text | Keyword search that matches on exact terms. | Queries with specific terms, proper nouns, product IDs, or technical jargon. |
| Hybrid | Combines ANN and full-text results using Reciprocal Rank Fusion (RRF). | General-purpose retrieval. The recommended starting point for most use cases. |
| Hybrid + reranker | Runs hybrid search, then re-scores results with a cross-encoder reranker model. | Higher precision when latency allows (typically under 1 second additional per query). |

### ANN (vector search)

ANN search converts a query into a vector embedding and finds documents whose embeddings are most similar. This is effective for understanding *meaning*. For example, a query like "how to fix a broken pipe" matches documents about plumbing even if they don't contain those exact words.

- **When ANN performs well**: Queries are conceptual, conversational, or use different vocabulary than the documents.
- **When ANN might underperform**: Queries rely on exact keywords, proper nouns, or domain-specific terminology that embeddings may not capture precisely.

### Full-text (keyword search)

Full-text search matches documents containing the query terms. Full-text search has high precision. When users search for specific names, codes, or technical terms, keyword matching finds exact hits that vector search might miss.

Use full-text or hybrid query options to search selected text columns, sort results, or return aggregate counts. See [Search selected text columns, sort results, and return aggregations (Beta)](#search-sort-facet-results).

- **When full-text performs well**: Queries contain specific identifiers, product names, error codes, or domain-specific terminology.
- **When full-text might underperform**: Queries are phrased differently from the documents or use synonyms and paraphrases.

### Hybrid search

Hybrid search runs both ANN and full-text searches in parallel, then merges the results using Reciprocal Rank Fusion (RRF). This combines the semantic understanding of vector search with the precision of keyword matching.

- **When hybrid search performs well**: The query workload is a mix of conceptual and keyword-heavy queries. Hybrid is the most robust general-purpose strategy.

### Reranker

The reranker is an optional second pass applied on top of any strategy. After initial retrieval, a cross-encoder model re-evaluates each result in the context of the query, producing more accurate relevance ordering.

The reranker typically improves quality by approximately 10% but adds latency. It's suitable for applications where quality matters most such as RAG chatbots, but potentially less suitable for high-throughput, low-latency search applications.
