---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Real-time mode limitations

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Known limitations for real-time mode (RTM) in Structured Streaming, including source, union, and mapPartitions restrictions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/limitations](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes known limitations for real-time mode in Structured Streaming.

## Source limitations

For Kinesis, Databricks recommends Enhanced Fan-Out (EFO) mode for the lowest latency. Also, frequent repartitions might negatively impact latency.

## Union limitations

The Union operator has some limitations:

- Self-union is not supported:
  - For Kafka, you can't use the same source data frame object and union derived data frames from it. As a workaround, use different DataFrames that read from the same source.
  - For Kinesis, you can't union data frames derived from the same Kinesis source with the same configuration. As a workaround, instead of using different DataFrames, you can assign a different `consumerName` option to each DataFrame.
- Stateful operators (for example, `aggregate`, `deduplicate`, `transformWithState`) can't be defined before the Union.
- Union with batch sources is not supported.

## `mapPartitions` limitation

`mapPartitions` in Scala and similar Python APIs (`mapInPandas`, `mapInArrow`) takes an iterator of the entire input partition and produces an iterator of the entire output with arbitrary mapping between input and output. These APIs can cause performance issues in real-time mode by blocking the entire output, which increases latency. The semantics of these APIs don't support watermark propagation well.

Use scalar UDFs combined with [Transform complex data types](<../06_Data_guides/complex_types.md>) or `filter` instead to achieve similar functionality.

## `transformWithStateInPandas` not supported

The `transformWithStateInPandas` operator is not supported in real-time mode. If you need custom stateful processing in Python with real-time mode, use the row-based `transformWithState` API instead. The row-based API provides the same stateful processing capabilities using `Row` objects rather than pandas DataFrames.

See [`transformWithState` in real-time mode](<reference.md#transformWithState>) for details on `transformWithState` behavior in real-time mode, and [Real-time mode examples](<examples/_index.md>) for a working Python example using the row-based API.
