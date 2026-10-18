---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/03_Endpoint_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - Endpoint options

[← Options for providing vector embeddings](<02_Options_for_providing_vector_embed.md>) · [How to set up AI Search →](<04_How_to_set_up_AI_Search.md>) · section 3/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Search provides the following options so you can select the endpoint configuration that meets the needs of your application.

Note

High QPS is available for standard endpoints only.

- **Standard** endpoints have a capacity of 320 million vectors at dimension 768.
  - With standard endpoints, you can use high QPS to support high sustained throughput. See [Scale AI Search endpoint throughput with high QPS](<../high_qps.md>).
- **Storage-optimized** endpoints have a larger capacity (over one billion vectors at dimension 768) and provide 10-20x faster indexing. Queries on storage-optimized endpoints have a slightly increased latency of about 250msec. Pricing for this option is optimized for the larger number of vectors. For pricing details, see the [AI Search pricing page](https://www.databricks.com/product/pricing/vector-search). For information on managing AI Search costs, see [AI Search cost management guide](<../cost_management.md>).

You specify the endpoint type when you create the endpoint.

See also [Storage-optimized endpoints limitations](#so-endpoints-limitations).
