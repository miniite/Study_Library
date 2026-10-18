---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/08_Streaming_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Streaming best practices

[← Manage pipelines with CI/CD and Declarative Automation Bundles](<07_Manage_pipelines_with_CI_CD_and_De.md>) · [Optimize pipeline performance →](<09_Optimize_pipeline_performance.md>) · section 8/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these patterns to manage state, control late data, and keep streaming pipelines reliable.

For more information, see [Optimize stateful processing with watermarks](<../stateful_processing/_index.md>), [Recover a pipeline from streaming checkpoint failure](<../recover_streaming/_index.md>), and [Backfilling historical data with pipelines](<../flows_backfill/_index.md>).

### Use watermarks for stateful operations

Watermarks bound the state that the pipeline keeps in memory during stateful streaming operations such as windowed aggregations and deduplication. Without a watermark, state grows unbounded as the pipeline accumulates data for every possible key, eventually causing out-of-memory errors on long-running pipelines.

A watermark specifies a timestamp column and a tolerance threshold for late data. Records that arrive after the threshold has passed are dropped. Choose a threshold that balances your tolerance for late data against the memory cost of keeping that state open.

The following example computes a one-minute tumbling window aggregation with a three-minute watermark:

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE event_counts AS
SELECT window(event_time, '1 minute') AS time_window, region, COUNT(*) AS cnt
FROM STREAM(events_raw)
  WATERMARK event_time DELAY OF INTERVAL 3 MINUTES
GROUP BY time_window, region;
```

#### Python

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import window

@dp.table
def event_counts():
    return (
        spark.readStream.table("events_raw")
            .withWatermark("event_time", "3 minutes")
            .groupBy(window("event_time", "1 minute"), "region")
            .count()
    )
```

Note

To ensure that aggregations are processed incrementally rather than fully recomputed on each update, you must define a watermark.

### Understand streaming state and full refresh

Streaming state is incremental: the pipeline builds and maintains state across updates rather than recomputing from scratch each time. This is what makes stateful streaming efficient, but it also means that if you change the logic of a stateful query (for example, modifying a watermark threshold or changing aggregation columns), the existing state is no longer compatible with the new logic. In this case, you must perform a full refresh to reprocess all historical data with the new logic and rebuild the state from scratch.

A full refresh can also lead to data loss if the source does not retain historical data. For example, a Kafka source with a short retention period may only have the last few minutes of data available at the time of the refresh, resulting in a table that contains far less data than before. Plan stateful query logic changes carefully, especially for high-volume streams where a full refresh is expensive or where the source has limited data retention. Using the [medallion architecture](#medallion) helps by creating bronze tables with minimal transformation, and allows silver or gold tables to recompute from the bronze tables with full history.

### Stream-stream joins

Stream-stream joins require a watermark on **both** sides of the join and a time-bounded join condition. The time interval in the join condition tells the streaming engine when no further matches are possible, allowing it to evict state that can no longer be matched. If you omit either the watermarks or the time-bound condition, state grows without bound.

The following example joins ad impression events with click events, requiring the click to occur within three minutes of the impression:

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE impression_clicks AS
SELECT imp.ad_id, imp.impression_time, clk.click_time
FROM STREAM(ad_impressions)
    WATERMARK impression_time DELAY OF INTERVAL 3 MINUTES AS imp
JOIN STREAM(user_clicks)
    WATERMARK click_time DELAY OF INTERVAL 3 MINUTES AS clk
ON imp.ad_id = clk.ad_id
  AND clk.click_time BETWEEN imp.impression_time
    AND imp.impression_time + INTERVAL 3 MINUTES;
```

#### Python

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import expr

dp.create_streaming_table("impression_clicks")

@dp.append_flow(target="impression_clicks")
def join_impressions_and_clicks():
    impressions = spark.readStream.table("ad_impressions") \
        .withWatermark("impression_time", "3 minutes")
    clicks = spark.readStream.table("user_clicks") \
        .withWatermark("click_time", "3 minutes")
    return impressions.alias("imp").join(
        clicks.alias("clk"),
        expr("""
            imp.ad_id = clk.ad_id AND
            clk.click_time BETWEEN imp.impression_time AND imp.impression_time + INTERVAL 3 MINUTES
        """),
        "leftOuter"
    ).select("imp.ad_id", "imp.impression_time", "clk.click_time")
```

When you join a stream against a static table (a snapshot join), the static table snapshot is refreshed at the start of each microbatch. This means late-arriving dimension records are not retroactively applied to facts that were already processed. If retroactive application is required, use a materialized view or restructure the pipeline.
