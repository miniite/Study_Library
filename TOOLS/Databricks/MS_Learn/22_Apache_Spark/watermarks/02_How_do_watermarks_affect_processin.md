---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks/02_How_do_watermarks_affect_processin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds - How do watermarks affect processing time and throughput?

[← What is a watermark?](<01_What_is_a_watermark.md>) · [Control late data threshold with a multiple watermarks policy →](<03_Control_late_data_threshold_with_a.md>) · section 2/6 of [Apply watermarks to control data processing thresholds](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Output modes control when a query with watermarks writes data to the sink. Watermarks are essential for throughput control in stateful streaming because they reduce the total amount of state information in memory. Not all output modes are supported for all stateful operations. See [Watermarks and output mode for windowed aggregations](#windowed-aggregations).

Selecting a watermark duration has tradeoffs:

- Shorter watermarks lower query latency because queries store less state information and write results after each watermark duration completes. However, short watermarks have low tolerance for late data.
- Longer watermarks have a high tolerance for late data. However, long watermarks increase query latency because queries must store more state information and wait to write results after a longer watermark duration.

## Watermarks and output mode for windowed aggregations

The following table shows processing behavior for queries with aggregation on a timestamp and a watermark:

| Output mode | Behavior |
| --- | --- |
| Append | The query writes rows to the target table after the watermark threshold has passed. All writes are delayed based on the lateness threshold. Old aggregation state is dropped after the threshold has passed. |
| Update | The query writes rows to the target table as results are calculated, and the query can update and overwrite rows as new data arrives. Old aggregation state is dropped after the threshold has passed. |
| Complete | Aggregation state isn't dropped. The query rewrites the target table for each trigger. |

## Watermarks and output modes for stream-stream joins

Joins between multiple streams only support append mode. Queries write matched records for each batch.

For inner joins, Databricks recommends that you set a watermark threshold on each streaming data source to allow the query to discard state information for old records. Without watermarks, Structured Streaming attempts to join every key from both sides of the join on each trigger, which might affect performance.

For outer joins, watermarking is mandatory. When a record is unmatched, the query writes a null value for that key. Because joins only support append mode, unmatched records aren't written until the lateness threshold passes.
