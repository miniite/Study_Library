---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks/03_Control_late_data_threshold_with_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds - Control late data threshold with a multiple watermarks policy

[← How do watermarks affect processing time and throughput?](<02_How_do_watermarks_affect_processin.md>) · [Apply watermarks to distinct operations →](<04_Apply_watermarks_to_distinct_opera.md>) · section 3/6 of [Apply watermarks to control data processing thresholds](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For multiple Structured Streaming inputs, you can set multiple watermarks to control tolerance thresholds for late data. Watermarks allow you to control state information and latency.

A streaming query can have multiple input streams that are unioned or joined together. For stateful operations, each of the input streams might require a different threshold for late data tolerance. Specify these thresholds using `withWatermark("eventTime", delay)` on each input stream. The following is an example query with [stream-stream joins](https://databricks.com/blog/2018/03/13/introducing-stream-stream-joins-in-apache-spark-2-3.html).

### Python

```python
input_stream1 = ...      # delays up to 1 hour
input_stream2 = ...      # delays up to 2 hours

(input_stream1.withWatermark("eventTime1", "1 hour")
  .join(
    input_stream2.withWatermark("eventTime2", "2 hours"),
    joinCondition)
)
```

### Scala

```scala
val inputStream1 = ...      // delays up to 1 hour
val inputStream2 = ...      // delays up to 2 hours

inputStream1.withWatermark("eventTime1", "1 hour")
  .join(
    inputStream2.withWatermark("eventTime2", "2 hours"),
    joinCondition)
```

While running the query with stateful operations, Structured Streaming individually tracks the maximum event time for each input stream, calculates watermarks based on the corresponding delay, and determines a single global watermark. By default, Structured Streaming uses the minimum as the global watermark. If a stream falls behind the others, a minimum global watermark prevents the query from accidentally marking data as late. For example, this might occur when one of the streams stops receiving data because of upstream failures. The global watermark safely moves at the pace of the slowest stream and delays the query output when necessary.

To reduce latency, set `spark.sql.streaming.multipleWatermarkPolicy` to `max` (default is `min`) to use the fastest stream's watermark as the global watermark. However, this configuration drops data from the slowest streams. Databricks recommends that you apply this configuration with caution.
