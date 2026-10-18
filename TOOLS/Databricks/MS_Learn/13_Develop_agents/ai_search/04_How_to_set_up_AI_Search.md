---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/04_How_to_set_up_AI_Search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - How to set up AI Search

[← Endpoint options](<03_Endpoint_options.md>) · [Requirements →](<05_Requirements.md>) · section 4/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use AI Search, you must create the following:

- An AI Search endpoint. This endpoint serves the AI Search index. You can query and update the endpoint using the REST API or the SDK. See [Create an AI Search endpoint](<../create_ai_search/_index.md>) for instructions.

  Endpoints scale up automatically to support the size of the index or the number of concurrent requests. Endpoints scale down automatically when an index is deleted.
- An AI Search index. With an AI Search index, you can use real-time approximate nearest neighbor (ANN) searches on a source table or view. Supported source types include Delta Lake tables, streaming tables, or managed tables using Iceberg v3 or above. The goal of the search is to identify documents that are similar to the query. AI Search indexes appear in and are governed by Unity Catalog. See [Create an AI Search index](<../create_ai_search/_index.md>) for instructions.

In addition, if you choose to have Databricks compute the embeddings, you can use a pre-configured Foundation Model APIs endpoint or create a model serving endpoint to serve the embedding model of your choice. See [Pay-per-token Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md#token-foundation-apis>) or [Create foundation model serving endpoints](<../../12_Unity_Gateway/create_foundation_model_endpoints/_index.md>) for instructions.

To query the model serving endpoint, you use either the REST API or the Python SDK. Your query can define filters based on any column in the source table. For details, see [Use filters on queries](<../query_ai_search/_index.md>), the [API reference](https://docs.databricks.com/api/workspace/vectorsearchendpoints), or the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).
