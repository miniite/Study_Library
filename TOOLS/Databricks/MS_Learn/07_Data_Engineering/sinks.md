---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sinks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/sinks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sinks in Lakeflow pipelines

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/sinks)

<!-- explainer:start -->
> **From Microsoft Learn** - Sinks in Lakeflow pipelines write pipeline output to external targets such as Apache Kafka, Azure Event Hubs, and custom Python destinations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/sinks](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/sinks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, pipeline flows write results to Delta tables managed by Unity Catalog, typically streaming tables or materialized views. Sinks are an alternative output target that let you write transformed data to destinations outside Databricks-managed storage, such as event streaming services or custom data stores.

Sinks are used with append flows. You define a sink using one of the sink APIs, then reference it as the `target` in your `append_flow` definition.

## When to use sinks

Databricks recommends using sinks when you need to:

- Build operational use cases with low latency, such as fraud detection, real-time analytics, or customer recommendations, where data must flow to a message bus rather than cloud storage. For workloads that require millisecond latency, see [Use real-time mode in Lakeflow pipelines](<real_time/_index.md>).
- Write transformed data to tables managed by an external Delta instance, including Unity Catalog managed and external tables.
- Perform reverse ETL into external systems, such as writing processed data back to Apache Kafka topics for consumption outside Azure Databricks.
- Write to a format not natively supported by Azure Databricks, using Python custom data sources.

## Sink types

Pipelines support the following sink types:

| Sink type | Description |
| --- | --- |
| Delta table sinks | Write to Unity Catalog managed or external Delta tables. Specify either a file path or a fully qualified table name. |
| Apache Kafka sinks | Write to Apache Kafka topics using the Kafka connector included in the pipeline runtime. |
| Azure Event Hubs sinks | Write to Azure Event Hubs using the Kafka interface. Uses the same options as Kafka sinks. |
| Python custom sinks | Write to any data store using a Python custom data source registered with `spark.dataSource.register`. |
| ForEachBatch sinks | Apply custom Python logic to each micro-batch of streaming data. Use when you need to write to multiple destinations, perform upserts, or use targets that don't support streaming writes natively. |

## Sink APIs

Pipelines provide two APIs for creating sinks:

- **`create_sink()`**: Creates a named sink of a supported type (Delta, Kafka, AEH, or Python custom data source). Only available in Python. See [Use sinks in pipelines](<ldp_sinks.md>).
- **`foreach_batch_sink()`**: Decorates a Python function that runs for each micro-batch of streaming data. Provides maximum flexibility for custom write logic. See [Use ForEachBatch to write to arbitrary data sinks in pipelines](<for_each_batch/_index.md>).

Both sink types are referenced as the `target` of an `append_flow`.

## Limitations

- Sinks are only available in Python. SQL is not supported.
- Only streaming queries are supported. Batch queries are not supported.
- Only `append_flow` can write to sinks; `create_auto_cdc_flow` and other flow types are not supported.
- Pipeline expectations are not supported for sinks.
- Running a full refresh does not clean up previously written data in sinks.

## Additional resources

- [Use sinks in pipelines](<ldp_sinks.md>)
- [Lakeflow pipelines](<ldp.md>)
- [Flows](<flows.md>)
