---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Structured Streaming concepts

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn core concepts for configuring incremental and near real-time workloads with Structured Streaming.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/concepts](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apache Spark Structured Streaming is a near real-time processing engine that offers end-to-end fault tolerance with exactly-once processing guarantees using familiar Spark APIs. Structured Streaming lets you express computation on streaming data in the same way you express a batch computation on static data. The Structured Streaming engine performs the computation incrementally and continuously updates the result as streaming data arrives.

For a step-by-step tutorial, see [Run your first Structured Streaming workload](<tutorial.md>).

## Read from a data stream

Use Structured Streaming to incrementally ingest data from supported data sources.

| Feature | Description |
| --- | --- |
| [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) | Incrementally and efficiently process new data files as they arrive in cloud storage. |
| [Delta Lake table streaming reads and writes](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake) | Use Delta Lake tables as streaming sources and sinks with exactly-once processing guarantees. |
| [SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/) | Connect to message buses, queues, and enterprise applications using SQL and Spark APIs. |
| [Micro-batch size](<batch_size.md>) | Limit input rates to maintain consistent batch sizes and prevent processing delays. |

## Write to a data sink

Configure how Structured Streaming delivers data to target systems.

| Feature | Description |
| --- | --- |
| [Checkpoints](<checkpoints/_index.md>) | Store processing state to enable fault tolerance and exactly-once delivery semantics. |
| [Output mode](<output_mode/_index.md>) | Choose between append, update, and complete modes for stateful streaming queries. |
| [Trigger intervals](<triggers.md>) | Set trigger intervals to balance latency and cost for your processing requirements. |
| [Real-time mode in Structured Streaming](<real_time.md>) | Process data for real-time workloads with end-to-end latency as low as five milliseconds. |

## Stateful and stateless processing

Stateless queries process rows without retaining state. Stateful queries maintain intermediate state for aggregations, joins, and deduplication.

| Feature | Description |
| --- | --- |
| [Stateless streaming queries](<stateless_streaming.md>) | Optimize queries that process data without maintaining intermediate state. |
| [Watermarks](<watermarks/_index.md>) | Control how long Structured Streaming waits for late-arriving data in stateful operations. |
| [Stateful streaming](<stateful_streaming.md>) | Manage aggregations, stream-stream joins, and deduplication using stateful operators. |

## Monitor and manage

Track query performance, apply optimizations, and govern data access for production Structured Streaming workloads.

| Feature | Description |
| --- | --- |
| [Monitor with StreamingQueryListener](<stream_monitoring/_index.md>) | Track query progress and performance metrics using the Spark UI and listener API. |
| [Govern with Unity Catalog](<unity_catalog.md>) | Configure Unity Catalog for streaming workloads with governance and access control. |
