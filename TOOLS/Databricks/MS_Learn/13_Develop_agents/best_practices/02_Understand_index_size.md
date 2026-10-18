---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices/02_Understand_index_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide - Understand index size

[← Factors that affect performance](<01_Factors_that_affect_performance.md>) · [Minimize embedding size →](<03_Minimize_embedding_size.md>) · section 2/6 of [AI Search performance guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Performance is highest when your index fits within a single vector search unit, with extra space to handle additional query load. As workloads scale beyond a single vector search unit (that is, 2M+ vectors for standard or 64M+ for storage-optimized), latency increases and QPS tapers off. Eventually, QPS plateaus at approximately 30 QPS (ANN).

Performance depends on many factors unique to each workload, such as query patterns, filters, vector dimensionality, and concurrency. The following numbers are reference points.

| SKU | Vectors | Dimension | Latency | QPS | Monthly queries |
| --- | --- | --- | --- | --- | --- |
| Standard | 10K | 768 | 20ms | 200+ | 500M+ |
|  | 10M | 768 | 40ms | 30 | 78M |
|  | 100M | 768 | 50ms | 30 | 78M |
| Storage-optimized | 10M | 768 | 300ms | 50 | 130M |
|  | 100M | 768 | 400ms | 40 | 100M |
|  | 1B | 768 | 500ms | 30 | 78M |
