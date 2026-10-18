---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/stateful_processing/05_Deduplicate_streaming_records"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateful processing with watermarks - Deduplicate streaming records

[← Perform windowed aggregations with watermarks](<04_Perform_windowed_aggregations_with.md>) · [Optimize pipeline configuration for stateful processing →](<06_Optimize_pipeline_configuration_fo.md>) · section 5/6 of [Optimize stateful processing with watermarks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use watermarks for stateful stream processing in Lakeflow pipelines (aggregations, joins, and deduplication) to bound state and enable incremental processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Structured Streaming has exactly-once processing guarantees but does not automatically de-duplicate records from data sources. For example, because many message queues have at-least once guarantees, duplicate records should be expected when reading from one of these message queues. You can use the `dropDuplicatesWithinWatermark()` function to de-duplicate records on any specified field, removing duplicates from a stream even if some fields differ (such as event time or arrival time). You must specify a watermark to use the `dropDuplicatesWithinWatermark()` function. All duplicate data that arrives within the time range specified by the watermark are dropped.

Ordered data is important because out-of-order data causes the watermark value to jump ahead incorrectly. Then, when older data arrives, it is considered late and dropped. Use the `withEventTimeOrder` option to process the initial snapshot in order based on the timestamp specified in the watermark. The `withEventTimeOrder` option can be declared in the code defining the dataset or in the [pipeline settings](<../configure_pipeline/_index.md>) using `spark.databricks.delta.withEventTimeOrder.enabled`. For example:

```json
{
  "spark_conf": {
    "spark.databricks.delta.withEventTimeOrder.enabled": "true"
  }
}
```

Note

The `withEventTimeOrder` option is supported only with Python.

In the following example, data is processed ordered by `clickTimestamp`, and records arriving within 5 seconds of each other that contain duplicate `userId` and `clickAdId` columns are dropped.

```python
clicksDedupDf = (
  spark.readStream
    .option("withEventTimeOrder", "true")
    .table("rawClicks")
    .withWatermark("clickTimestamp", "5 seconds")
    .dropDuplicatesWithinWatermark(["userId", "clickAdId"]))
```
