---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateless_streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stateless-streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateless streaming queries

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stateless-streaming)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to optimize stateless Structured Streaming queries using AQE, AOS, and shuffle partition configuration in Databricks Runtime 18.0 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stateless-streaming](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stateless-streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes optimization features available for stateless streaming queries in Databricks Runtime 18.0 and above.

Stateless Structured Streaming queries process data without maintaining intermediate state. These queries do not use stateful operators such as streaming aggregations, `dropDuplicates`, or stream-stream joins. Examples include queries that use stream-static joins, `MERGE INTO` with Delta Lake tables, and other operations that only track which rows have been processed from source to sink.

## Adaptive Query Execution and Auto Optimized Shuffle

Azure Databricks supports Adaptive Query Execution (AQE) and Auto Optimized Shuffle (AOS) for stateless streaming queries. These features help optimize streaming workloads that use stream-static joins, `MERGE INTO` with Delta Lake tables, and similar operations.

To enable AQE for stateless streaming queries, set the following configuration to `true`. This is enabled by default:

```ini
spark.sql.adaptive.streaming.stateless.enabled true
```

To enable AOS for stateless streaming queries, enable AQE and set the following configuration:

```ini
spark.sql.shuffle.partitions auto
```

## Change shuffle partitions during query restart

Stateless streaming queries support changing the number of shuffle partitions when you restart a query. This allows you to adjust parallelism to accommodate varying input volumes.

This feature is especially useful for historical backfill scenarios. For example, you can process historical backfill with higher parallelism and then reduce parallelism for real-time input.

To change the number of shuffle partitions, set the following configuration to your desired value and restart the query:

```ini
spark.sql.shuffle.partitions <number>
```
