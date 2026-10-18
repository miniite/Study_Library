---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/metrics/04_Compute_cache_hit_rate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metrics dashboard - Compute cache hit rate

[← Postgres connections count](<03_Postgres_connections_count.md>) · [Working set size →](<05_Working_set_size.md>) · section 4/5 of [Metrics dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Monitor system and database metrics for your Lakebase Postgres project using the metrics dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Compute cache hit rate metrics graph](<../../_media/metric_compute_cache_hit_rate_f952fd_b1488e.png>)

The **Compute cache hit rate** graph shows the percentage of read requests served from your compute cache rather than from storage. Reads served from storage are more costly and can result in slower query performance.

For OLTP workloads, aim for a cache hit rate of 99% or better. If your rate is below 99%, your working set may not fit in memory, resulting in slower performance. To improve the cache hit rate, increase your compute size to expand the compute cache. The ideal ratio depends on your workload: workloads with sequential scans of large tables may perform acceptably with a slightly lower ratio.

Important

The compute cache stores frequently accessed data in your compute's local memory, reducing the need to read from storage. The compute cache can use up to 75% of your compute's RAM. For example, a compute with 8 GB RAM has a 6 GB compute cache. For optimal performance, size your compute so that your working set fits within the compute cache.
