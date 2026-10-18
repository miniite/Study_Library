---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide

**Learn page, split into 6 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Search is built for fast, scalable retrieval. AI Search performance depends on many factors, including SKU choice, index size, query type, vector dimensionality, authentication methods, and how your application handles traffic spikes. Most workloads perform well out of the box, but for situations where you need to scale or optimize latency, this guide presents practical tips and common patterns to help you configure your system for optimal performance.

Databricks AI Search was formerly known as Databricks Vector Search.

## Sections (read in order)

1. [Factors that affect performance](<01_Factors_that_affect_performance.md>)
2. [Understand index size](<02_Understand_index_size.md>)
3. [Minimize embedding size](<03_Minimize_embedding_size.md>)
4. [Avoid scale-to-zero for production](<04_Avoid_scale_to_zero_for_production.md>)
5. [Plan for query spikes](<05_Plan_for_query_spikes.md>)
6. [Use the Python SDK](<06_Use_the_Python_SDK.md>)
