---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks/05_Drop_duplicates_within_watermark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds - Drop duplicates within watermark

[← Apply watermarks to distinct operations](<04_Apply_watermarks_to_distinct_opera.md>) · [Use case examples →](<06_Use_case_examples.md>) · section 5/6 of [Apply watermarks to control data processing thresholds](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 13.3 LTS or above, you can use a unique identifier to deduplicate records within a watermark threshold.

Structured Streaming guarantees exactly-once processing but doesn't deduplicate records from data sources. Use `dropDuplicatesWithinWatermark` to remove duplicates on any field, even when fields differ across duplicate records, such as event time or arrival time.

With `dropDuplicatesWithinWatermark`, queries always deduplicate records that arrive within the watermark threshold. Queries might also deduplicate records that arrive outside the threshold, but this isn't guaranteed. To guarantee queries drop all duplicates, set the watermark threshold to be greater than the maximum timestamp difference between duplicate events.

You must specify a watermark to use the `dropDuplicatesWithinWatermark` method:

### Python

```python
streamingDf = spark.readStream. ...

# deduplicate using guid column with watermark based on eventTime column
(streamingDf
  .withWatermark("eventTime", "10 hours")
  .dropDuplicatesWithinWatermark(["guid"])
)
```

### Scala

```scala
val streamingDf = spark.readStream. ...  // columns: guid, eventTime, ...

// deduplicate using guid column with watermark based on eventTime column
streamingDf
  .withWatermark("eventTime", "10 hours")
  .dropDuplicatesWithinWatermark(Seq("guid"))
```
