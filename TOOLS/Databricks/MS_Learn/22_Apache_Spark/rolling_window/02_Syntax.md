---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/rolling_window/02_Syntax"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rolling windows in Structured Streaming - Syntax

[← Requirements + How rolling windows work](<01_Requirements_How_rolling_windows_w.md>) · [Examples →](<03_Examples.md>) · section 2/3 of [Rolling windows in Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use rolling windows in Structured Streaming to compute time-based aggregations over an advancing frontier, for real-time features and low-latency monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Call `rollingWindow()` on a streaming DataFrame:

### Python

```python
from pyspark.sql.streaming.rolling_window import RollingWindow
from pyspark.sql import functions as F

df.rollingWindow(
    partitionBy="user_id",
    orderBy="event_time",
    frontierSpec=RollingWindow.FrontierSpec(
        delay="0 seconds",
        alias="frontier",
    ),
    measures=[
        F.sum("value").over(RollingWindow.preceding(RollingWindow.Range("10 minutes"))),
        F.count("value").alias("non_null_value_count"),  # No .over() = lifetime window
    ],
)
```

### Scala

```scala
import org.apache.spark.sql.streaming.RollingWindow
import org.apache.spark.sql.streaming.RollingWindow.{FrontierSpec, Range, preceding}
import org.apache.spark.sql.functions._

df.rollingWindow(
  partitionBy = Seq("user_id"),
  orderBy = "event_time",
  frontierSpec = FrontierSpec(delay = "0 seconds", alias = "frontier"),
  measures = Seq(
    sum("value").over(preceding(Range("10 minutes"))),
    count("value")
  )
)
```

The `rollingWindow()` operator takes the following parameters:

| Parameter | Description |
| --- | --- |
| `partitionBy` | Required. One or more columns to group events by. |
| `orderBy` | Required. The timestamp column that orders events. Must be a `TimestampType` column. |
| `frontierSpec` | The frontier definition. Set `delay` to control how far the frontier lags behind processing time, and `alias` to name the output frontier column. |
| `measures` | A list of aggregate expressions. Add `.over()` for a bounded window, or omit it for a lifetime window. |

## Supported aggregate functions

Rolling windows support the following aggregate functions:

- `sum`
- `count`
- `avg`
- `min`
- `max`
- `stddev`, including sample (`stddev_samp`) and population (`stddev_pop`) variants
- `variance`, including sample (`var_samp`) and population (`var_pop`) variants
- `approx_count_distinct`
- `approx_percentile`
- Scala `Aggregator` UDAFs registered with `functions.udaf`. Supported on classic compute only. For an example, see [Example 3: Scala UDAF](#example-udaf).
