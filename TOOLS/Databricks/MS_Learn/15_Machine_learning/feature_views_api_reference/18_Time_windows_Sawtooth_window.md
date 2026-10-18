---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/18_Time_windows_Sawtooth_window"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Time windows - Sawtooth window

[← Time windows - Sliding window](<17_Time_windows_Sliding_window.md>) · [Materialization triggers →](<19_Materialization_triggers.md>) · section 18/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A sawtooth window is an aggregation that supports highly fresh updates for recent events together with daily compaction of historic data. Its trailing (older) edge advances in fixed, daily steps while the leading (recent) edge stays current with the latest events, so the effective window length "saws" over the course of each day. Most of the window is served from data in the Stream's ingestion table, and only the two most recent days come from the live stream. This is a compromise that efficiently computes long-duration windows (scaling to years) while staying responsive to fresh updates.

![A sawtooth window: the leading edge tracks the latest events while the trailing edge advances in daily steps, so the covered window "saws" over each day.](<../../_media/sawtooth_window_5f78b3_248e17.png>)

Sawtooth windows are materialized on a hybrid batch and streaming path. A batch pipeline maintains the bulk of the window, while a streaming pipeline keeps the most recent data fresh in real time. The two are merged on read, so to the model or serving consumer it is a single feature.

Because the historic portion of the window is computed by the batch pipeline, a sawtooth feature is ready to serve shortly after materialization begins, even when the window spans months or years. A rolling window is only complete after its full window duration has elapsed. The minimum `window_duration` must be greater than two days (the enforced lower bound). Databricks recommends a sawtooth window for durations longer than 7 days. For windows longer than two days and up to seven days, choose between the fixed-length precision of a [rolling window](#rolling-window) and the faster production readiness of a sawtooth window.

Note

A sawtooth feature relies on history that is already present. The Stream's ingestion table must contain data covering at least the full window duration, or the computed window is incomplete. Before 2 full days have elapsed, the feature reflects only the data materialized so far. It is not recommended to serve the feature in production until 2 full days have elapsed. An aggregation over an empty window returns 0 for `Sum` and `Count`, and null for `Avg`, `Min`, `Max`, `First`, `Last`, `VarPop`, `VarSamp`, `StddevPop`, and `StddevSamp`.

To tell whether a sawtooth feature is ready, open the Feature View in Catalog Explorer. In the [Materialized features section](<../explore_feature_views.md#materialized-features-section>), the batch backfill is complete once the feature's last materialization time advances and its status shows success. The streaming portion is materialized by a Lakeflow declarative pipeline. After the Feature View passes validation, the materialized feature links to that pipeline, where you can monitor its run status.

Sawtooth windows require a [`StreamSource`](#streamsource) and are materialized with [`StreamingMode`](#streamingmode).

```python
class SawtoothWindow(TimeWindow):
    window_duration: datetime.timedelta
```

A sawtooth window's edges move differently from a rolling window's: the leading edge tracks the latest event, while the trailing edge advances once per day rather than continuously. Each day at a fixed 18:00 UTC cutoff, the trailing edge steps forward to that day's UTC-midnight boundary. As a result, the effective window is slightly longer than `window_duration` and grows through the day before snapping back one day at the next cutoff. Training and serving use the same 18:00 UTC cutoff, so offline training and online serving stay consistent.

| Parameter | Constraints |
| --- | --- |
| `window_duration` | Must be greater than two days. A duration that is not a whole number of days (for example, `timedelta(days=3, minutes=15)`) is allowed, but the window is still updated at daily granularity. |

Sawtooth windows support the `Sum`, `Avg`, `Count`, `Min`, `Max`, `First`, `Last`, `VarPop`, `VarSamp`, `StddevPop`, and `StddevSamp` [aggregation functions](#aggregation-functions).

#### Sawtooth window example

The following example shows a 7-day count of a user's transactions. The leading edge tracks the current event while the trailing edge steps forward one day at a time. For events on March 10, the window reaches back to about March 3. As March 10 goes on, the leading edge keeps advancing while the trailing edge holds, so the covered span grows. Then, at the start of March 11, the trailing edge steps to about March 4. The effective window is always a little longer than seven days. The two most recent days are served from the live stream, and the earlier days are served from the Stream's ingestion table.

```python
from databricks.feature_engineering.entities import SawtoothWindow
from datetime import timedelta

# 7-day window kept continuously fresh with streaming data
window = SawtoothWindow(window_duration=timedelta(days=7))
```

#### Sawtooth window limitations

- The `delay` parameter is not supported.
- `SourceLateness.settling_delay` is not supported.
- Aggregation functions other than `Sum`, `Avg`, `Count`, `Min`, `Max`, `First`, `Last`, `VarPop`, `VarSamp`, `StddevPop`, and `StddevSamp` are not supported (for example, `ApproxCountDistinct`, `ApproxPercentile`, `FirstN`, `LastN`, `FirstDistinct`, and `LastDistinct`).
- Sawtooth windows require a `StreamSource`. A `DeltaTableSource` is not supported.
