---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/02_Options_for_providing_vector_embed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - Options for providing vector embeddings

[← How does AI Search work?](<01_How_does_AI_Search_work.md>) · [Endpoint options →](<03_Endpoint_options.md>) · section 2/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create an AI Search index in Databricks, you must first decide how to provide vector embeddings. Databricks supports three options.

### Option 1: Delta Sync Index with embeddings computed by Databricks

With this option, use a source that contains data in text format. Supported source types include Delta Lake tables, streaming tables, or managed tables using Iceberg v3 or above. Databricks calculates the embeddings, using a model that you specify, and optionally saves the embeddings to a table in Unity Catalog. As the source is updated, the index stays synced with it.

The following diagram illustrates the process:

1. Calculate query embeddings. Query can include metadata filters.
2. Perform similarity search to identify most relevant documents.
3. Return the most relevant documents and append them to the query.

![AI Search index, Databricks calculates embeddings](<../../_media/calculate_embeddings_1f5abe_3d38d0.png>)

### Option 2: Delta Sync Index with self-managed embeddings

With this option, use a source that contains pre-calculated embeddings. Supported source types include Delta Lake tables, streaming tables, or managed tables using Iceberg v3 or above. As the source is updated, the index stays synced with it.

Note

It is not possible to convert a self-managed embedding index to a Databricks-managed index. If you later decide to use managed embeddings, you must create a new index and recompute embeddings.

The following diagram illustrates the process:

1. Query consists of embeddings and can include metadata filters.
2. Perform similarity search to identify most relevant documents. Return the most relevant documents and append them to the query.

![AI Search index, precalculated embeddings](<../../_media/precalculated_embeddings_85cf56_157e2b.png>)

### Option 3: Direct Vector Access Index

With this option, you must manually update the index using the REST API when the embeddings table changes.

The following diagram illustrates the process:

![AI Search index, precalculated embeddings with no automatic sync](<../../_media/precalculated_embeddings_no_sync_6fb705_e63f4d.png>)

### Option 4: Full-text search index on storage-optimized endpoints (Beta)

With this option, you create a Delta Sync Index on a storage-optimized endpoint without any embedding columns. The index supports keyword-based full-text search using BM25 scoring, without requiring vector embeddings. This is useful for searching exact terms, identifiers, or keywords in text data.

Note

You can also use `query_type="FULL_TEXT"` to perform keyword searches on existing AI Search indexes on both standard and storage-optimized endpoints. This option is for creating a dedicated index that contains no embeddings at all.

Dedicated full-text search indexes are only available on storage-optimized endpoints and require triggered sync mode. See [Create a full-text search index (Beta)](<../create_ai_search/_index.md>) for instructions.
