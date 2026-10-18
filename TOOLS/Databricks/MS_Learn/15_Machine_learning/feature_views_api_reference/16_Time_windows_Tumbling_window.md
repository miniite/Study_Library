---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/16_Time_windows_Tumbling_window"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Time windows - Tumbling window

[← Time windows - Rolling window](<15_Time_windows_Rolling_window.md>) · [Time windows - Sliding window →](<17_Time_windows_Sliding_window.md>) · section 16/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For features defined using tumbling windows, aggregations are computed over a pre-determined fixed-length window that advances by a slide interval, producing non-overlapping windows that fully partition time. As a result, each event in the source contributes to exactly one window. Features at time `t` aggregate data from windows ending at or before `t` (exclusive). Windows start at the Unix epoch.

```python
class TumblingWindow(TimeWindow):
    window_duration: datetime.timedelta
    delay: Optional[datetime.timedelta] = None
    offset: Optional[datetime.timedelta] = None
    start_time: Optional[datetime.datetime] = None
```

The following table lists the parameters for a tumbling window.

| Parameter | Constraints |
| --- | --- |
| `window_duration` | Must be > 0 |
| `delay` (optional) | Must be ≥ 0. Shifts the analytic window backward from the evaluation timestamp. |
| `offset` (optional) | Must be ≥ 0 and shorter than `window_duration`. Shifts window boundaries from midnight UTC. |
| `start_time` (optional) | Earliest event-time boundary at which the feature can emit an output. |

```python
from databricks.feature_engineering.entities import TumblingWindow
from datetime import timedelta

window = TumblingWindow(
    window_duration=timedelta(days=1),
    delay=timedelta(hours=2),
    offset=timedelta(hours=22),
)
```

#### Tumbling window example

- `window_duration=timedelta(days=5)`: This creates pre-determined fixed-length windows of 5 days each. Example: Window #1 spans Day 0 to Day 4, Window #2 spans Day 5 to Day 9, Window #3 spans Day 10 to Day 14, and so on. Specifically, Window #1 includes all events with timestamps starting at `00:00:00.00` on Day 0 up to (but not including) any events with timestamp `00:00:00.00` on Day 5. Each event belongs to exactly one window.
