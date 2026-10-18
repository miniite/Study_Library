---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/01_How_does_AI_Search_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - How does AI Search work?

[← overview](<_index.md>) · [Options for providing vector embeddings →](<02_Options_for_providing_vector_embed.md>) · section 1/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Search uses the Hierarchical Navigable Small World (HNSW) algorithm for its approximate nearest neighbor (ANN) searches and the L2 distance metric to measure embedding vector similarity. If you want to use cosine similarity you need to normalize your datapoint embeddings before feeding them into the vector search algorithm. When the data points are normalized, the ranking produced by L2 distance is the same as the ranking produced by cosine similarity.

AI Search also supports hybrid keyword-similarity search, which combines vector-based embedding search with traditional keyword-based search techniques. This approach matches exact words in the query while also using a vector-based similarity search to capture the semantic relationships and context of the query.

By integrating these two techniques, hybrid keyword-similarity search retrieves documents that contain not only the exact keywords but also those that are conceptually similar, providing more comprehensive and relevant search results. This method is particularly useful in RAG applications where source data has unique keywords such as SKUs or identifiers that are not well suited to pure similarity search.

For details about the API, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html) and [Query an AI Search index](<../query_ai_search/_index.md>).

### Similarity search calculation

The similarity search calculation uses the following formula:

![reciprocal of 1 plus the squared distance](<../../_media/similarity_score_140252_4b52fe.png>)

where `dist` is the Euclidean distance between the query `q` and the index entry `x`:

![Eucidean distance, square root of the sum of squared differences](<../../_media/euclidean_distance_e70de7_f27350.png>)

### Keyword search algorithm

Relevance scores are calculated using [Okapi BM25](https://en.wikipedia.org/wiki/Okapi_BM25). All text or string columns are searched, including the source text embedding and metadata columns in text or string format. The tokenization function splits at word boundaries, removes punctuation, and converts all text to lowercase.

### How similarity search and keyword search are combined

The similarity search and keyword search results are combined using the Reciprocal Rank Fusion (RRF) function.

RRF first rescores each document from each method using the scores:

![RRF equation for ANN](<../../_media/rrf_equation_ann_58f2fb_0f9c3c.png>)

![RRF equation for keyword search](<../../_media/rrf_equation_keyword_3235af_36b086.png>)

`rrf_param` controls the relative importance of higher-ranked and lower-ranked documents. Based on the literature, `rrf_param` is set to 60.

Scores are normalized so that the highest possible score is 1 using the following normalization factor:

![normalization](<../../_media/rrf_normalization_62655b_04947c.png>)

The final score for each document is calculated as follows:

![final score](<../../_media/final_score_9075a9_09be1a.png>)

The documents with the highest final scores are returned.
