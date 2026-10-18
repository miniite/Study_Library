---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/metrics/05_Working_set_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metrics dashboard - Working set size

[← Compute cache hit rate](<04_Compute_cache_hit_rate.md>) · [overview ↑](<_index.md>) · section 5/5 of [Metrics dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Monitor system and database metrics for your Lakebase Postgres project using the metrics dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Working set size metrics graph](<../../_media/metric_working_set_size_0957c0_3f3dd0.png>)

Your working set is the size of the distinct set of Postgres pages (relation data and indexes) accessed in a given time interval. For optimal performance and consistent latency, size your compute so that the working set fits into the compute cache for quick access.

The **Working set size** graph visualizes the amount of data accessed (calculated as unique pages accessed × page size) over a given interval. The graph displays:

**5m (5 minutes)**: The data accessed in the last 5 minutes.

**15m (15 minutes)**: The data accessed in the last 15 minutes.

**1h (1 hour)**: The data accessed in the last hour.

**Compute cache size**: The size of the compute cache, determined by the size of your compute. Larger computes have larger caches.

For optimal performance, your compute cache should be larger than your working set size for a given time interval. If your working set size is larger than the compute cache size, increase the maximum size of your compute to improve the cache hit rate. For compute sizing options and specifications, see [Compute specifications](<../manage_computes/_index.md>).

If your workload pattern doesn't change much over time, compare the 1-hour working set size with the compute cache size and ensure that the working set size is smaller than the compute cache size.

## Replication delay bytes

![Replication delay bytes metrics graph](<../../_media/metric_replication_delay_bytes_81b020_da76a8.png>)

The **Replication delay bytes** graph shows the total size, in bytes, of data sent from the primary compute but not yet applied on the replica. A larger value indicates a higher backlog of data waiting to be replicated, which may suggest issues with replication throughput or resource availability on the replica.

Note

This graph is only visible when selecting a read replica compute from the Compute drop-down menu. For more information about read replicas, see [Read replicas](<../read_replicas.md>).

## Replication delay seconds

![Replication delay seconds metrics graph](<../../_media/metric_replication_delay_seconds_007a8c_d109ae.png>)

The **Replication delay seconds** graph shows the time delay, in seconds, between the last transaction committed on the primary compute and the application of that transaction on the replica. A higher value suggests that the replica is behind the primary, potentially due to network latency, high replication load, or resource constraints on the replica.

Note

This graph is only visible when selecting a read replica compute from the Compute drop-down menu. For more information about read replicas, see [Read replicas](<../read_replicas.md>).

## Additional resources

- [Active queries](<../active_queries.md>)
- [Query performance](<../query_performance.md>)
- [System operations](<../operations.md>)
- [Autoscaling](<../autoscaling.md>)
- [Scale to zero](<../scale_to_zero.md>)
