---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/19_Materialization_triggers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Materialization triggers

[← Time windows - Sawtooth window](<18_Time_windows_Sawtooth_window.md>) · [overview ↑](<_index.md>) · section 19/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Triggers control when a materialization pipeline runs. The trigger type depends on the feature type.

### `CronSchedule`

Use `CronSchedule` for batch aggregation features. By default, Azure Databricks derives a schedule from the aggregation window. A derived schedule accounts for the window period, window `delay` and `offset`, and source `settling_delay` so that a run does not publish a window before its source data is expected to be complete. Derived schedules support tumbling and sliding windows.

To request a derived schedule, omit the cron expression. `CronSchedule()` and the explicit `CronSchedule(mode=CronScheduleMode.DERIVED)` form are equivalent:

```python
from databricks.feature_engineering.entities import (
    CronSchedule,
    CronScheduleMode,
)

trigger = CronSchedule(mode=CronScheduleMode.DERIVED)
```

Do not set `quartz_cron_expression` with `CronScheduleMode.DERIVED`. When you retrieve the materialized feature, the returned schedule can contain the cron expression that Azure Databricks computed.

To control the schedule directly, provide a Quartz cron expression. `CronScheduleMode.MANUAL` is inferred when you provide an expression:

```python
from databricks.feature_engineering.entities import CronSchedule

trigger = CronSchedule(
    quartz_cron_expression="0 0 * * * ?",  # Hourly
    timezone_id="UTC",
)
```

### `TableTrigger`

Use `TableTrigger` for `ColumnSelection` features or aggregation features (`AggregationFunction`) backed by a `DeltaTableSource`. The pipeline runs whenever the upstream Delta table receives a new commit.

For aggregation features, the pipeline is throttled so it does not run on every commit. The pipeline runs at most once per half the feature's window length, but never more often than every 5 minutes. For example, a feature with a 1-hour tumbling window runs at most once every 30 minutes, or a feature with an 8-hour window runs at most once every 4 hours. The 5-minute floor applies when half the window is smaller than that, so windows that are 10 minutes or less run at most once every 5 minutes. Aggregation features whose window is under 5 minutes cannot use `TableTrigger`, use a streaming trigger instead.

```python
from databricks.feature_engineering.entities import TableTrigger

trigger = TableTrigger()
```

### `StreamingMode`

Use `StreamingMode` for features backed by a `StreamSource`. The pipeline runs as a continuous streaming pipeline.

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    StreamSource, Feature, AggregationFunction, Sum,
    RollingWindow, OnlineStoreConfig, StreamingMode,
)
from datetime import timedelta

fe = FeatureEngineeringClient()

stream_source = StreamSource(full_name="my_catalog.my_schema.my_stream")

streaming_feature = fe.create_feature(
    source=stream_source,
    entity=["value.user_id"],
    timeseries_column="value.event_time",
    function=AggregationFunction(
        operator=Sum(input="value.amount"),
        time_window=RollingWindow(window_duration=timedelta(hours=1)),
    ),
    catalog_name="my_catalog",
    schema_name="my_schema",
    name="user_purchase_sum",
)

fe.materialize_features(
    features=[streaming_feature],
    online_config=OnlineStoreConfig(
        catalog_name="my_catalog",
        schema_name="my_schema",
        table_name_prefix="streaming_features_serving",
        online_store_name="feature_store_online",
    ),
    trigger=StreamingMode(),
)
```

### Choosing a trigger

Each feature uses one trigger; the options by feature type are:

| Feature type | Trigger | When it runs |
| --- | --- | --- |
| Aggregation (`AggregationFunction`) from `DeltaTableSource` | `CronSchedule` | On a derived or manual schedule |
| Aggregation (`AggregationFunction`) from `DeltaTableSource` | `TableTrigger` | On each source table commit |
| `ColumnSelection` (from `DeltaTableSource`) | `TableTrigger` | On each source table commit |
| Features from `StreamSource` | `StreamingMode` | Continuous streaming |

You cannot materialize features that require different trigger types in a single `materialize_features` call. Issue separate calls instead.
