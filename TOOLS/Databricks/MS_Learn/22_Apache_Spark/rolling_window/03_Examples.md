---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/rolling_window/03_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rolling windows in Structured Streaming - Examples

[← Syntax](<02_Syntax.md>) · [overview ↑](<_index.md>) · section 3/3 of [Rolling windows in Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use rolling windows in Structured Streaming to compute time-based aggregations over an advancing frontier, for real-time features and low-latency monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Example 1: Per-user rolling revenue over the last hour

The following example computes a per-user rolling revenue sum over the last hour and writes updates to Kafka:

```python
from pyspark.sql.streaming.rolling_window import RollingWindow
from pyspark.sql import functions as F

result = events_df.rollingWindow(
    partitionBy="user_id",
    orderBy="event_time",
    frontierSpec=RollingWindow.FrontierSpec(delay="0 seconds"),
    measures=[
        F.sum("revenue")
        .over(RollingWindow.preceding(RollingWindow.Range("1 hour")))
        .alias("rolling_revenue"),
    ],
)

(
    result.select(
        F.col("user_id").cast("string").alias("key"),
        F.to_json(F.struct("__frontier", "rolling_revenue")).alias("value"),
    )
    .writeStream.format("kafka")
    .option("kafka.bootstrap.servers", "<host1:port1,host2:port2>")
    .option("topic", "<topic-name>")
    .outputMode("update")
    .start()
)
```

### Example 2: Mixed bounded and lifetime windows

The following example computes two bounded aggregates and one lifetime aggregate in a single operator:

```python
result = events_df.rollingWindow(
    partitionBy=["region", "product"],
    orderBy="event_time",
    frontierSpec=RollingWindow.FrontierSpec(delay="10 seconds", alias="window_ts"),
    measures=[
        F.sum("revenue").over(RollingWindow.preceding(RollingWindow.Range("1 hour"))),
        F.avg("price").over(RollingWindow.preceding(RollingWindow.Range("10 minutes"))),
        F.count("value"),  # Lifetime: non-null values since the stream started
    ],
)
```

The output schema is `(region, product, window_ts, sum(revenue), avg(price), count(value))`.

### Example 3: Scala UDAF

Note

Scala `Aggregator` UDAFs are supported only on classic compute.

The following example defines a custom average as a Scala `Aggregator`, registers it with `udaf`, and uses it as a measure over a 10-minute bounded window:

```scala
import org.apache.spark.sql.{Encoder, Encoders}
import org.apache.spark.sql.expressions.Aggregator
import org.apache.spark.sql.functions._
import org.apache.spark.sql.streaming.RollingWindow.{FrontierSpec, Range, preceding}

case class AvgBuffer(sum: Long, count: Long)

object CustomAverage extends Aggregator[Long, AvgBuffer, java.lang.Double] {
  override def zero: AvgBuffer = AvgBuffer(0L, 0L)
  override def reduce(buffer: AvgBuffer, value: Long): AvgBuffer =
    AvgBuffer(buffer.sum + value, buffer.count + 1)
  override def merge(left: AvgBuffer, right: AvgBuffer): AvgBuffer =
    AvgBuffer(left.sum + right.sum, left.count + right.count)
  override def finish(buffer: AvgBuffer): java.lang.Double =
    if (buffer.count == 0) null else buffer.sum.toDouble / buffer.count
  override def bufferEncoder: Encoder[AvgBuffer] = Encoders.product
  override def outputEncoder: Encoder[java.lang.Double] = Encoders.DOUBLE
}

val customAvg = udaf(CustomAverage)

val result = events.rollingWindow(
  partitionBy = Seq("user_id"),
  orderBy = "event_time",
  frontierSpec = FrontierSpec(delay = "0 seconds", alias = "frontier"),
  measures = Seq(
    customAvg(col("value").cast("long"))
      .over(preceding(Range("10 minutes")))
      .as("custom_avg_10m")
  )
)
```

## Limitations

- Use `update` output mode. The `append` and `complete` output modes aren't supported.
- Each measure can have at most one `.over()` clause. You can't chain window specifications.
- You can't combine rolling windows with regular Spark window functions. A single column expression can't use both `.over(WindowSpec)` and `.over(RollingWindow...)`.
- The frontier advances by processing time only. Event-time frontiers aren't supported.
- Scala `Aggregator` UDAFs are supported only on classic compute.
- Databricks recommends using rolling window durations less than or equal to 7 days. Durations greater than 7 days might require substantial executor storage and cause slow performance or cluster failures.
