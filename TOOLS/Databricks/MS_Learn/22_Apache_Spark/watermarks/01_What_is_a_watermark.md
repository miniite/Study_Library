---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks/01_What_is_a_watermark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds - What is a watermark?

[← overview](<_index.md>) · [How do watermarks affect processing time and throughput? →](<02_How_do_watermarks_affect_processin.md>) · section 1/6 of [Apply watermarks to control data processing thresholds](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During processing, Structured Streaming keeps state across micro-batches. Streaming queries use state to incrementally update results instead of recomputing everything after each micro-batch. Watermarks control the threshold for when a query stops processing a state entity.

Common examples of state entities include:

- Aggregations over a time window.
- Unique keys in a join between two streams.

To declare a watermark on a streaming DataFrame, specify a timestamp field and a lateness threshold. As new data arrives, the state manager tracks the most recent timestamp in the specified field and processes only records within the lateness threshold.

Queries always process records that arrive within the threshold. Queries might still process records that arrive outside the threshold, but this isn't guaranteed.

The following example applies a 10 minute watermark threshold to a windowed count:

### Python

```python
from pyspark.sql.functions import window

(df
  .withWatermark("event_time", "10 minutes")
  .groupBy(
    window("event_time", "5 minutes"),
    "id")
  .count()
)
```

### Scala

```scala
import org.apache.spark.sql.functions.window

df
  .withWatermark("event_time", "10 minutes")
  .groupBy(
    window($"event_time", "5 minutes"),
    $"id")
  .count()
```

In this example:

- The `event_time` column is used to define a 10 minute watermark and a 5 minute tumbling window.
- A count is collected for each `id` observed for each non-overlapping 5 minute window.
- State information is maintained for each count until the end of the window is 10 minutes older than the latest observed `event_time`.

Important

In a `groupBy()` and `window()` operation, reference columns by name, `"<colName>"` or `col("<colName>")`, to ensure the event time marker is preserved. In Scala, you can also use `$colName`.
