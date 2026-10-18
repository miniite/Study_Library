---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices/04_Avoid_scale_to_zero_for_production"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide - Avoid scale-to-zero for production

[← Minimize embedding size](<03_Minimize_embedding_size.md>) · [Plan for query spikes →](<05_Plan_for_query_spikes.md>) · section 4/6 of [AI Search performance guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Search supports two types of embeddings with different performance tradeoffs.

Managed embeddings are the most convenient. With managed embeddings, Databricks generates embeddings for both your rows and queries automatically. At query time, the query text is passed to a model serving endpoint to generate the embedding, which adds latency. If the embedding model is external, it also introduces additional network overhead.

Self-managed embeddings let you compute embeddings in advance and pass the vectors directly at query time. This avoids runtime generation and enables the fastest retrieval. All of the performance numbers included in this article are based on self-managed embeddings.

For real-time production use cases, avoid model endpoints that scale to zero. Cold starts can delay responses by several minutes or even cause failures if the endpoint is inactive when a query arrives.
