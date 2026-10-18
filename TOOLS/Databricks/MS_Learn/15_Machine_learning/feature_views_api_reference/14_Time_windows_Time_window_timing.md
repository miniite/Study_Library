---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/14_Time_windows_Time_window_timing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Time windows - Time window timing

[← Time windows](<13_Time_windows.md>) · [Time windows - Rolling window →](<15_Time_windows_Rolling_window.md>) · section 14/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `delay` to evaluate a window at an earlier analytic point in time. For example, a 30-day window with a 7-day delay computes a 30-day value as of one week before the evaluation time. `delay` is independent of source arrival time. To model the time that source data takes to arrive, configure [`SourceLateness.settling_delay`](#deltatablesource) instead.

When both settings are present, they compose. Azure Databricks treats the window as complete after the source settling delay and evaluates it using the analytic delay.

Use `offset` to change the alignment of fixed window boundaries. By default, tumbling windows and sliding windows are aligned to midnight UTC. For example, an offset of 22 hours aligns a daily boundary to 22:00 UTC. To approximate boundaries in a local time zone, configure a static offset relative to UTC. The offset does not adjust for daylight saving time, shift the evaluation time, or model late-arriving data.

The following table summarizes support for these fields:

| Field | Supported windows | Constraint |
| --- | --- | --- |
| `delay` | Rolling, tumbling, and sliding | Must be a non-negative `datetime.timedelta` |
| `offset` | Tumbling and sliding | Must be non-negative and shorter than the period\* |
| `SourceLateness.settling_delay` | Rolling, tumbling, and sliding features | Must be a non-negative `datetime.timedelta` |
| `start_time` | Rolling, tumbling, and sliding | Must be a `datetime.datetime` |

\*Period: For a tumbling window, the offset must be shorter than `window_duration`. For a sliding window, it must be shorter than `slide_duration`.

#### Start time

Use `start_time` to set the earliest event-time boundary in UTC at which a feature can emit an output. The boundary is inclusive. `start_time` gates outputs. It does not restrict the historical source rows that a window can read, and it does not change the window alignment. If `start_time` falls between two aligned boundaries, the first eligible fixed-window output is the next boundary.

With `start_time`, fixed-duration windows can emit before a full window duration has elapsed in the source. These early outputs use whatever source history is available. For example, consider a sliding window with a one-year `window_duration` and a one-day `slide_duration`, over a source whose data begins on January 1, 2024:

- Without `start_time`, the feature first emits on January 1, 2025, once a full one-year window can be formed.
- With `start_time` set to August 21, 2024, the feature first emits on August 21, 2024. That output covers only the source history available so far, from January 1, 2024. The window reaches its full one-year span on January 1, 2025, and produces complete outputs from then on.

Because `start_time` does not change window alignment, a value between two aligned boundaries does not create a new boundary. For a tumbling window with daily boundaries at midnight UTC, a `start_time` of 06:00 UTC first emits at the next midnight boundary. A `start_time` that lands exactly on a boundary emits at that boundary, because the boundary is inclusive.

If `start_time` is unset, tumbling windows and fixed-duration sliding windows first emit at an aligned boundary after a full window can be formed. Lifetime sliding windows and rolling windows emit as soon as eligible source data exists.

Note

`start_time` is supported for batch features that use `DeltaTableSource` with rolling, tumbling, or sliding windows. It is not supported with `StreamSource` or `SawtoothWindow`.

For example:

```python
from datetime import datetime, timedelta
from databricks.feature_engineering.entities import SlidingWindow

window = SlidingWindow(
    window_duration=timedelta(days=365),
    slide_duration=timedelta(days=1),
    start_time=datetime(2024, 8, 21),
)
```
