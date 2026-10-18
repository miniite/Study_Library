---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - Limitations

[← Resource and data size limits](<07_Resource_and_data_size_limits.md>) · [overview ↑](<_index.md>) · section 8/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Struct and map columns have the following limitations:
  - Struct fields must resolve to primitive values.
  - Arrays and maps can't be nested inside structs. `ARRAY<STRUCT>` isn't supported.
  - Maps must be top-level columns with string keys and primitive values.
- The column name `_id` is reserved. If your source table has a column named `_id`, rename it before creating an AI Search index.
- Row and column level permissions are not supported. However, you can implement your own application level ACLs using the filter API.
- You cannot clone an index into a different workspace. You can make cross-workspace requests using the Databricks SDK or REST API.
- Index capacity is provisioned based on the source table size at index creation time. Starting with a small source table limits how much the index can grow and can result in capacity-exhausted errors, so size the source table to match your expected data volume before creating the index.

### Storage-optimized endpoints limitations

The limitations in this section apply only to [storage-optimized endpoints](#endpoint-options).

- Continuous sync mode is not supported.
- Columns to sync is not supported.
- Embedding dimension must be divisible by 16.
- Incremental update is partially supported. Every sync must rebuild portions of the AI Search index.
  - For managed indexes, any embeddings previously computed are reused if the source row has not changed.
  - You should anticipate a significant end-to-end reduction in time required for a sync compared to the standard endpoints. Datasets with 1 billion embeddings should complete a sync in under 8 hours. Smaller datasets will take less time to sync.
- FedRAMP compliant workspaces are not supported.
- To use a custom embedding model for a managed Delta Sync index, the [AI Query for Custom Models and External Models](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query) preview must be enabled. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>) to learn how to enable previews.
- Storage-optimized endpoints support up to 1 billion embeddings of vectors of 768 dimensions. If you have a larger scale use case, reach out to your account team.

## Additional resources

- [Deploy Your LLM Chatbot With Retrieval Augmented Generation (RAG), Foundation Models and AI Search](https://www.databricks.com/resources/demos/tutorials/data-science-and-ai/lakehouse-ai-deploy-your-llm-chatbot).
- [Create AI Search endpoints and indexes](<../create_ai_search/_index.md>)
- [Query an AI Search index](<../query_ai_search/_index.md>)
- [AI Search example notebooks](<../example_notebooks.md>)
