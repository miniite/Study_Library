---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks/04_Apply_watermarks_to_distinct_opera"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds - Apply watermarks to distinct operations

[← Control late data threshold with a multiple watermarks policy](<03_Control_late_data_threshold_with_a.md>) · [Drop duplicates within watermark →](<05_Drop_duplicates_within_watermark.md>) · section 4/6 of [Apply watermarks to control data processing thresholds](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `distinct` operation tracks every unique record in state. Without a watermark, state grows indefinitely and can cause memory issues. Specify a watermark on a timestamp field to bound state and remove old records after the threshold passes.

The following example applies a watermark to a `distinct` operation:

### Python

```python
streamingDf = spark.readStream. ...  # columns: eventTime, id, value, ...

# Apply watermark before distinct operation
(streamingDf
  .withWatermark("eventTime", "1 hour")
  .distinct()
)
```

### Scala

```scala
val streamingDf = spark.readStream. ...  // columns: eventTime, id, value, ...

// Apply watermark before distinct operation
streamingDf
  .withWatermark("eventTime", "1 hour")
  .distinct()
```

In this example, the streaming query removes duplicate records that arrive within 1 hour of the latest observed `eventTime`. The query drops state information for deduplication after the threshold passes.

Important

To deduplicate specific columns instead of all columns, use `dropDuplicates()` or `dropDuplicatesWithinWatermark()` instead of `distinct`. See [Drop duplicates within watermark](#drop-duplicates).
