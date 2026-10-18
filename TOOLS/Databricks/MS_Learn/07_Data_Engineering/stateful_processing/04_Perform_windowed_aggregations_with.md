---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/stateful_processing/04_Perform_windowed_aggregations_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateful processing with watermarks - Perform windowed aggregations with watermarks

[← Use watermarks with stream-stream joins](<03_Use_watermarks_with_stream_stream.md>) · [Deduplicate streaming records →](<05_Deduplicate_streaming_records.md>) · section 4/6 of [Optimize stateful processing with watermarks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Use watermarks for stateful stream processing in Lakeflow pipelines (aggregations, joins, and deduplication) to bound state and enable incremental processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common stateful operation on streaming data is a windowed aggregation. Windowed aggregations are similar to grouped aggregations, except that aggregate values are returned for the set of rows that are part of the defined window.

A window can be defined as a certain length, and an aggregation operation can be performed on all rows that are part of that window. Spark Streaming supports three types of windows:

- **Tumbling (fixed) windows**: A series of fixed-sized, non-overlapping, and contiguous time intervals. An input record belongs to only a single window.
- **Sliding windows**: Similar to tumbling windows, sliding windows are fixed-sized, but windows can overlap, and a record can fall into multiple windows.

When data arrives past the end of the window plus the length of the watermark, no new data is accepted for the window, the result of the aggregation is emitted, and the state for the window is dropped.

The following example calculates a sum of impressions every 5 minutes using a fixed window. In this example, the select clause uses the alias `impressions_window`, and then the window itself is defined as part of the `GROUP BY` clause. The window must be based on the same timestamp column as the watermark, the `clickTimestamp` column in this example.

```sql
CREATE OR REFRESH STREAMING TABLE
  gold.adImpressionSeconds
AS SELECT
  impressionAdId, window(clickTimestamp, "5 minutes") as impressions_window, sum(impressionSeconds) as totalImpressionSeconds
FROM STREAM
  (silver.adImpressionClicks)
WATERMARK
  clickTimestamp DELAY OF INTERVAL 3 MINUTES
GROUP BY
  impressionAdId, window(clickTimestamp, "5 minutes")
```

A similar example in Python to calculate profit over hourly fixed windows:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import expr, window

@dp.table()
def profit_by_hour():
  return (
    spark.readStream.table("sales")
      .withWatermark("timestamp", "1 hour")
      .groupBy(window("timestamp", "1 hour").alias("time"))
      .agg(expr("sum(profit) AS profit"))
  )
```
