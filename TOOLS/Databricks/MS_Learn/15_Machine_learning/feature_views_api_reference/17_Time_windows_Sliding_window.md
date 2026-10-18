---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/17_Time_windows_Sliding_window"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Time windows - Sliding window

[← Time windows - Tumbling window](<16_Time_windows_Tumbling_window.md>) · [Time windows - Sawtooth window →](<18_Time_windows_Sawtooth_window.md>) · section 17/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For features defined using sliding windows, aggregations are computed over a window that advances by a slide interval. A sliding window can have either a fixed duration or a lifetime duration. Fixed-duration windows overlap, so each source event can contribute to feature aggregation for multiple windows. A lifetime window includes all source events before the window end. Features at time `t` aggregate data from windows ending at or before `t` (exclusive). Windows are aligned to the Unix epoch.

```python
class SlidingWindow(TimeWindow):
    window_duration: Optional[datetime.timedelta]
    slide_duration: datetime.timedelta
    delay: Optional[datetime.timedelta] = None
    offset: Optional[datetime.timedelta] = None
    start_time: Optional[datetime.datetime] = None
```

The following table lists the parameters for a sliding window.

| Parameter | Constraints |
| --- | --- |
| `window_duration` | Must be positive for a fixed-duration window. Set to `None` for a lifetime window. |
| `slide_duration` | Must be positive. For a fixed-duration window, it must also be shorter than `window_duration`. |
| `delay` (optional) | Must be ≥ 0. Shifts the analytic window backward from the evaluation timestamp. |
| `offset` (optional) | Must be ≥ 0 and shorter than `slide_duration`. Shifts window boundaries from midnight UTC. |
| `start_time` (optional) | Earliest event-time boundary at which the feature can emit an output. |

```python
from databricks.feature_engineering.entities import SlidingWindow
from datetime import timedelta

window = SlidingWindow(
    window_duration=timedelta(days=7),
    slide_duration=timedelta(days=1),
    delay=timedelta(hours=2),
    offset=timedelta(hours=22),
)
```

#### Sliding window example

- `window_duration=timedelta(days=5), slide_duration=timedelta(days=1)`: This creates overlapping 5-day windows that advance by 1 day each time. Example: Window #1 spans Day 0 to Day 4, Window #2 spans Day 1 to Day 5, Window #3 spans Day 2 to Day 6, and so on. Each window includes events from `00:00:00.00` on the start day up to (but not including) `00:00:00.00` on the end day. Because windows overlap, a single event can belong to multiple windows (in this example, each event belongs to up to 5 different windows).

#### Lifetime window

Set `window_duration=None` to create a lifetime window. At each slide boundary, the feature aggregates all source events for the entity with timestamps earlier than that boundary. For example, a one-day slide produces a cumulative value once per day.

Lifetime windows are supported only by `SlidingWindow`. `RollingWindow` and `TumblingWindow` require a finite `window_duration`.

Note

Lifetime windows require a `databricks-feature-engineering` client version that supports `window_duration=None` and workspace enablement. Earlier client versions do not support this syntax.

```python
from datetime import timedelta
from databricks.feature_engineering.entities import (
    AggregationFunction,
    DeltaTableSource,
    Feature,
    SlidingWindow,
    Sum,
)

lifetime_spend = Feature(
    source=DeltaTableSource(
        catalog_name="main",
        schema_name="store",
        table_name="transactions",
    ),
    entity=["user_id"],
    timeseries_column="transaction_time",
    function=AggregationFunction(
        Sum(input="amount"),
        SlidingWindow(
            window_duration=None,
            slide_duration=timedelta(days=1),
        ),
    ),
    name="lifetime_spend",
)
```
