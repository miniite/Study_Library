---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks/06_Use_case_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds - Use case examples

[← Drop duplicates within watermark](<05_Drop_duplicates_within_watermark.md>) · [overview ↑](<_index.md>) · section 6/6 of [Apply watermarks to control data processing thresholds](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples show advanced windowing use cases:

### Use tumbling windows to calculate hour sales totals

Tumbling windows are fixed-size with non-overlapping intervals. Each input row belongs to exactly one window. Use tumbling windows to compute discrete time-period aggregations, such as hourly sales totals:

#### Python

```python
from pyspark.sql.functions import window, sum

hourly_sales = (orders
  .withWatermark("timestamp", "1 hour")
  .groupBy(window("timestamp", "1 hour"))
  .agg(sum("amount").alias("total_sales"))
)
```

#### Scala

```scala
import org.apache.spark.sql.functions.{window, sum}

val hourlySales = orders
  .withWatermark("timestamp", "1 hour")
  .groupBy(window($"timestamp", "1 hour"))
  .agg(sum($"amount").alias("total_sales"))
```

In this example:

- `window("timestamp", "1 hour")` groups orders into non-overlapping 1-hour intervals, such as 5 to 6 AM and 6 to 7 AM.
- `withWatermark("timestamp", "1 hour")` keeps each window's aggregate in state until the window end timestamp is 1 hour older than the maximum order timestamp.

### Use sliding windows to calculate rolling aggregates

Sliding windows are fixed-size with intervals that can overlap. A single row can belong to multiple windows. Use sliding windows to compute rolling aggregates, such as sales over a rolling 6-hour period:

#### Python

```python
from pyspark.sql.functions import window, sum

rolling_sales = (orders
  .withWatermark("timestamp", "1 hour")
  .groupBy(window("timestamp", "6 hours", slideDuration="1 hour"))
  .agg(sum("amount").alias("total_sales"))
)
```

#### Scala

```scala
import org.apache.spark.sql.functions.{window, sum}

val rollingSales = orders
  .withWatermark("timestamp", "1 hour")
  .groupBy(window($"timestamp", "6 hours", "1 hour"))
  .agg(sum($"amount").alias("total_sales"))
```

In this example:

- `window("timestamp", "6 hours", slideDuration="1 hour")` groups orders into 6-hour intervals that advance by 1 hour, for example, 5 to 11 AM and 6 AM to 12 PM.
- `withWatermark("timestamp", "1 hour")` keeps each window's aggregate in state until the window end timestamp is 1 hour older than the maximum order timestamp.
- `slideDuration` must be less than or equal to the `windowDuration`.

### Use session windows to check user activity

Session windows have no fixed size. A window opens when a row arrives and closes after a gap duration that contains no new rows. Use session windows to aggregate activity bursts between long idle periods, such as a user's page views within a 30-minute period:

#### Python

```python
from pyspark.sql.functions import session_window, sum

sessionized_page_views = (activity
  .withWatermark("timestamp", "1 hour")
  .groupBy("user_id", session_window("timestamp", gapDuration="30 minutes"))
  .agg(sum("page_views").alias("total_page_views"))
)
```

#### Scala

```scala
import org.apache.spark.sql.functions.{session_window, sum}

val sessionizedPageViews = activity
  .withWatermark("timestamp", "1 hour")
  .groupBy($"user_id", session_window($"timestamp", "30 minutes"))
  .agg(sum($"page_views").alias("total_page_views"))
```

In this example:

- `session_window("timestamp", gapDuration="30 minutes")` opens a window when the first page view arrives. Each subsequent page view that arrives within 30 minutes extends the window. When no page view arrives within 30 minutes, the window closes and the next page view starts a new window.
- `withWatermark("timestamp", "1 hour")` keeps each session's aggregate in state until the window end timestamp is 1 hour older than the maximum page view timestamp.
- The `timeColumn` argument for `window()` and `session_window()` must be of `TimestampType` or `TimestampNTZType`.
- Use `current_timestamp()` to define windows based on processing time rather than event time.
- You can set window durations from microseconds up to days. Month durations and longer are not supported.
- Use `complete` output mode with windowed aggregations to keep all window state indefinitely. Use `append` output mode with an appropriate watermark to bound state growth and prevent memory issues for large data sets. For more detail on output mode behavior, see [Watermarks and output mode for windowed aggregations](#windowed-aggregations).
