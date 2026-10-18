---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices/01_Factors_that_affect_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide - Factors that affect performance

[← overview](<_index.md>) · [Understand index size →](<02_Understand_index_size.md>) · section 1/6 of [AI Search performance guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Performance isn’t a single number. It’s a range that depends on workload characteristics, configuration choices, and client implementation. This guide is designed to help you build a clear mental model of how performance works so you can use AI Search most effectively.

The following are the key factors that influence how the system behaves:

- SKU choice: standard or storage-optimized.
- Index size: number of vectors stored.
- Embedding size: typically 384–1536.
- Query type: approximate nearest neighbor (ANN) or hybrid.
- Number of requested results: higher values increase retrieval time.
- Embedding type: managed or self-managed.
- Query load: how much traffic hits the endpoint over time.
- Authentication method: how your app connects to Databricks.

The rest of this article provides practical tips for tuning each of these variables and explains how they affect search latency and query throughput in real-world deployments.

## Pick the right SKU

AI Search offers two SKUs, each designed to balance latency, scalability, and cost efficiency depending on the workload. Choosing the right SKU for your application is the first lever for tuning performance.

In general:

- Choose standard endpoints when latency is critical and your index is well under 320M vectors.
- Choose storage-optimized endpoints when you're working with 10M+ vectors, can tolerate some extra latency, and need better cost efficiency per vector (up to 7x cheaper).

The following table shows some expected performance guidelines.

| SKU | Latency | QPS | Endpoint capacity | Vector search unit (VSU) size |
| --- | --- | --- | --- | --- |
| Standard | 20–50 ms | 30–200+ | 320M vectors | 2M vectors |
| Storage-optimized | 300–500 ms | 30–50 | 1B vectors | 64M vectors |
