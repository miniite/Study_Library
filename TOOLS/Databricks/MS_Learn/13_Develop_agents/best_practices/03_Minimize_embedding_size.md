---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices/03_Minimize_embedding_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide - Minimize embedding size

[← Understand index size](<02_Understand_index_size.md>) · [Avoid scale-to-zero for production →](<04_Avoid_scale_to_zero_for_production.md>) · section 3/6 of [AI Search performance guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Vector dimensionality refers to the number of features in each vector. Typical values are 384, 768, 1024, or 1536. Higher dimensions provide more expressive representations that can improve quality, but come at a compute cost. Lower-dimensional vectors require less computation during retrieval, which translates into faster query times and higher QPS. Conversely, higher-dimensional vectors increase compute load and reduce throughput.

As a general rule, choose the smallest dimensionality that preserves retrieval quality for your use case.

For example, reducing dimensionality by a factor of two (say, from 768 to 384) typically improves QPS by about 1.5x and reduces latency by about 20%, depending on the index size and query pattern. These gains compound further at very low dimensionalities. For example, using 64-dimensional vectors can deliver dramatically higher QPS and significantly lower latency compared to the 768-dimension benchmarks shown in the table. That makes 384 dimensions and below especially attractive for high-throughput, latency-sensitive use cases, as long as retrieval quality remains acceptable.

## Use ANN for efficiency, and use hybrid when necessary

Use ANN queries whenever possible. They are the most compute-efficient and support the highest QPS.

Use hybrid search when necessary. Hybrid search improves recall in some applications, especially where domain-specific keywords are important. Hybrid search typically uses about twice as many resources as ANN and can significantly reduce throughput.

## Use 10–100 results

Each query includes a `num_results` parameter, which is the number of search results to return. This value directly impacts performance. Retrieving more results requires deeper scanning of the index, which increases latency and reduces QPS. The effect becomes more significant at higher values. For example, increasing `num_results` by 10x can double query latency and reduce QPS capacity by 3x, depending on index size and configuration.

As a best practice, keep `num_results` in the range of 10–100 unless your application specifically requires more. Try out different `num_results` values using realistic queries to understand the impact on your workload.
