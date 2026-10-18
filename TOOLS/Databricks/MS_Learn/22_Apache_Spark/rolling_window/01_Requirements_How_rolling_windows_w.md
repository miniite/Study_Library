---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/rolling_window/01_Requirements_How_rolling_windows_w"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rolling windows in Structured Streaming - Requirements + How rolling windows work

[← overview](<_index.md>) · [Syntax →](<02_Syntax.md>) · section 1/3 of [Rolling windows in Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use rolling windows in Structured Streaming to compute time-based aggregations over an advancing frontier, for real-time features and low-latency monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Databricks Runtime 19 and above.
- Micro-batch mode: classic compute (Standard or Dedicated access mode) or serverless compute.
- Real-time mode: classic compute (Standard or Dedicated access mode). In Lakeflow pipelines, real-time mode also runs on serverless compute through pipeline configuration. See [Use real-time mode in Lakeflow pipelines](<../../07_Data_Engineering/real_time/_index.md>).

For more information, see [Execution modes](#execution-modes).

A rolling window query groups events by one or more partition columns, orders them by a timestamp column, and computes aggregates relative to a frontier. Each output row includes the frontier value as a timestamp column.

### Frontier

The frontier defines the current "now" for the operator. It advances based on processing time (wall clock), and can optionally lag behind by a configurable `delay`. A delay is useful to absorb slight ingestion delays so that in-flight events are counted before the frontier passes them.

Define the frontier with `FrontierSpec`:

```python
# Frontier with a 5-second delay, emitted as a column named "window_time"
RollingWindow.FrontierSpec(delay="5 seconds", alias="window_time")
```

### Bounded windows

A bounded window aggregates data within a fixed duration, looking backward from the frontier. Define the lookback with `.over()`:

```python
# Sum of "value" over the last hour
F.sum("value").over(RollingWindow.preceding(RollingWindow.Range("1 hour")))
```

### Lifetime windows

A lifetime window accumulates data from the start of the stream with no expiration. To create a lifetime window, omit `.over()`:

```python
# Running count of non-null values since the stream started
F.count("value")
```

### Execution modes

Rolling windows run in both micro-batch mode and [real-time mode](<../real_time.md>). The frontier behaves differently in each:

- **Micro-batch mode**: The frontier is fixed for each micro-batch. Each partition key emits at most one output row per batch.
- **Real-time mode**: The frontier advances continuously during a batch. A partition key can emit multiple output rows within a single batch as the frontier moves.

### Late events and watermarks

A rolling window sets the window boundary from the processing-time frontier, but you can apply an event-time watermark to drop late-arriving events. Add `.withWatermark()` before `rollingWindow()`, using the same column you pass to `orderBy`:

```python
df.withWatermark("event_time", "5 seconds").rollingWindow(
    partitionBy="user_id",
    orderBy="event_time",
    frontierSpec=RollingWindow.FrontierSpec(delay="0 seconds"),
    measures=[F.sum("value").over(RollingWindow.preceding(RollingWindow.Range("10 minutes")))],
)
```

An event whose event time is at or below the watermark is dropped, even when it falls within the window's time range. Without a watermark, every event that falls within the window is aggregated, including late arrivals. Watermarks apply in both micro-batch and real-time mode, and the watermark position is checkpointed, so it's restored when a query restarts.
