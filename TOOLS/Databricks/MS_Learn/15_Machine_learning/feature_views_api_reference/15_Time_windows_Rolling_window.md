---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/15_Time_windows_Rolling_window"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Time windows - Rolling window

[← Time windows - Time window timing](<14_Time_windows_Time_window_timing.md>) · [Time windows - Tumbling window →](<16_Time_windows_Tumbling_window.md>) · section 15/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

`RollingWindow` was previously named `ContinuousWindow`. If you are migrating from an earlier SDK version, update your imports accordingly.

Rolling windows are up-to-date and real-time aggregates, typically used over streaming data. In streaming pipelines, the rolling window emits a new row only when the contents of the fixed-length window change, such as when an event enters or leaves. When a rolling window feature is used in training pipelines, an accurate point-in-time feature calculation is performed on the source data using the fixed-length window duration immediately preceding a specific event's timestamp. This helps prevent online-offline skew or data leakage. Features at time `T` aggregate events from [`T` − duration, `T`).

```python
class RollingWindow(TimeWindow):
    window_duration: datetime.timedelta
    delay: Optional[datetime.timedelta] = None
    start_time: Optional[datetime.datetime] = None
```

The following table lists the parameters for a rolling window. The window start and end times are based on these parameters as follows:

- Start time: `evaluation_time - window_duration - delay` (inclusive)
- End time: `evaluation_time - delay` (exclusive)

| Parameter | Constraints |
| --- | --- |
| `delay` (optional) | Must be ≥ 0. Shifts the analytic window backward from the evaluation timestamp. Use `SourceLateness.settling_delay` to model a consistent baseline for source arrival delay in your stream. |
| `window_duration` | Must be > 0 |
| `start_time` (optional) | Earliest event-time boundary at which the feature can emit an output. |

```python
from databricks.feature_engineering.entities import RollingWindow
from datetime import timedelta

# Look back 7 days from evaluation time
window = RollingWindow(window_duration=timedelta(days=7))
```

Define a rolling window with delay using code below.

```python
# Compute a 7-day value as of one day before the evaluation time
window = RollingWindow(
    window_duration=timedelta(days=7),
    delay=timedelta(days=1)
)
```

#### Rolling window examples

- `window_duration=timedelta(days=7)`: This creates a 7-day lookback window ending at the current evaluation time. For an event at 2:00 PM on Day 7, this includes all events from 2:00 PM on Day 0 up to (but not including) 2:00 PM on Day 7.
- `window_duration=timedelta(hours=1), delay=timedelta(minutes=30)`: This creates a 1-hour lookback window ending 30 minutes before the evaluation time. For an event at 3:00 PM, this includes all events from 1:30 PM up to (but not including) 2:30 PM.

#### Use `Last` to bound the freshness of a latest value

Combine `Last` with `RollingWindow` when a latest value is valid only for a limited time. At an evaluation time, the feature returns the value from the row with the latest timestamp in this interval:

`[evaluation_time - delay - window_duration, evaluation_time - delay)`

If the latest row in the interval contains a null value, the feature returns null. If you want to exclude null input values, set a `filter_condition` on the source.

This combination differs from `ColumnSelection`. `ColumnSelection` returns the latest observed non-null value without expiring it based on age.

For batch features, this combination has a special online-only materialization mode. It supports only `DeltaTableSource`, `Last`, `RollingWindow`, and `TableTrigger`. See [Materialize freshness-bounded latest values](<../materialized_features/_index.md>).
