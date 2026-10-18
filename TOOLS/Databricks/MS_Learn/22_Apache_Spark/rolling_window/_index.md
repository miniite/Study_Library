---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/rolling_window"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rolling windows in Structured Streaming

**Learn page, split into 3 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window)

<!-- explainer:start -->
> **From Microsoft Learn** - Use rolling windows in Structured Streaming to compute time-based aggregations over an advancing frontier, for real-time features and low-latency monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/rolling-window); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A rolling window computes time-based aggregations over a continuously advancing *frontier*. Unlike tumbling or sliding windows, which assign each event to a fixed time bucket, a rolling window emits updated aggregates as the frontier moves forward and older events fall out of range. Use rolling windows for real-time feature serving and low-latency monitoring, where you need the current value of an aggregate over a recent lookback period.

Rolling windows support the following:

- **Bounded windows** that aggregate over a fixed lookback duration, such as the last 10 minutes.
- **Lifetime windows** that accumulate all data since the stream started.
- **Multiple windows in one operator**, so you can compute different lookback durations in a single call.

## Sections (read in order)

1. [Requirements + How rolling windows work](<01_Requirements_How_rolling_windows_w.md>)
2. [Syntax](<02_Syntax.md>)
3. [Examples](<03_Examples.md>)
