---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/07_Resource_and_data_size_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - Resource and data size limits

[← Data protection and authentication](<06_Data_protection_and_authentication.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes resource and data size limits for AI Search endpoints and indexes:

| Resource | Granularity | Limit |
| --- | --- | --- |
| AI Search endpoints | Per workspace | 500 |
| Embeddings (Delta Sync index) | Per standard endpoint | ~ 320,000,000 at 768 embedding dimension ~ 160,000,000 at 1536 embedding dimension ~ 80,000,000 at 3072 embedding dimension (scales approximately linearly) |
| Embeddings (Direct Vector Access index) | Per standard endpoint | ~ 2,000,000 at 768 embedding dimension |
| Embeddings (storage-optimized endpoint) | Per storage-optimized endpoint | ~ 1,000,000,000 at 768 embedding dimension |
| Embedding dimension | Per index | 4096 |
| Indexes | Per endpoint | 50 |
| Columns | Per index | 50 |
| Columns |  | Supported types: Bytes, short, integer, long, float, double, boolean, string, timestamp, date, array, struct, map |
| Metadata fields | Per index | 50 |
| Index name | Per index | 128 characters |

The following limits apply to the creation and update of AI Search indexes:

| Resource | Granularity | Limit |
| --- | --- | --- |
| Row size for Delta Sync Index | Per index | 100KB |
| Embedding source column size for Delta Sync index | Per Index | 32764 bytes |
| Bulk upsert request size limit for Direct Vector index | Per Index | 10MB |
| Bulk delete request size limit for Direct Vector index | Per Index | 10MB |

The following limits apply to the query API.

| Resource | Granularity | Limit |
| --- | --- | --- |
| Query text length | Per query | 32764 characters |
| Tokens when using hybrid search | Per query | 1024 words or 2-byte characters |
| Filter conditions | Per filter clause | 1024 elements |
| Maximum number of results returned (approximate nearest neighbor search) | Per query | 10,000 |
| Maximum number of results returned (hybrid keyword-similarity search) | Per query | 200 |
| Maximum number of results returned (full-text search) | Per query | 10,000 |
| Response size | Per query | 10MB |
