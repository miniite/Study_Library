---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/03_Materialize_freshness_bounded_late"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - Materialize freshness-bounded latest values

[← ColumnSelection materialization](<02_ColumnSelection_materialization.md>) · [On-demand features and materialization →](<04_On_demand_features_and_materializa.md>) · section 3/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A batch `Last` aggregation with a `RollingWindow` gives an online feature a time-to-live (TTL): its value expires out of the online store when no source value falls within the window. This is useful when the age of a value determines whether it is safe to serve. For example, a device state from the last hour can be served, while an older state resolves to null instead of remaining available indefinitely.

A `RollingWindow` defines an explicit duration that gives the feature TTL-like behavior. For example, if the source publishes values daily and you want to keep only values from the last seven days, use a `RollingWindow` with a seven-day duration. On each trigger, materialization does a full replace of the online table, so values that fall outside the window are removed on a predictable schedule. This produces the same result as a streaming `Last` with a `RollingWindow`, but costs less because it does not run compute continuously.

This publish pattern is similar to a feature table with a TTL that is published in snapshot mode. If you maintain a set of feature tables and want to use them alongside other Feature Views, you can adapt them to the Feature Views authoring framework. Use a batch `Last` with a `RollingWindow` and a `TableTrigger`.

This combination has a special online-only materialization mode with the following requirements:

- The source must be a `DeltaTableSource`.
- The aggregation function must be `Last`, and its window must be a `RollingWindow`.
- The materialization must provide an `OnlineStoreConfig`, omit `OfflineStoreConfig`, and use `TableTrigger`.

In the following example, `latest_device_state_1h` is a registered Feature that meets these requirements:

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import OnlineStoreConfig, TableTrigger

fe = FeatureEngineeringClient()

materialized = fe.materialize_features(
    features=[latest_device_state_1h],
    online_config=OnlineStoreConfig(
        catalog_name="main",
        schema_name="feature_store",
        table_name_prefix="latest_device_state_serving",
        online_store_name="device_state_store",
    ),
    trigger=TableTrigger(),
)
```

For offline training and batch scoring, the feature engineering client computes the point-in-time value directly from the source. It does not read an offline materialization for this feature.

### Considerations

- **Expiry advances only on a trigger.** The online value and its expiry advance when a source table commit triggers a materialization refresh. Time passing alone does not trigger a refresh. If the source stops publishing, the last materialized value remains in the online store until a later commit triggers a refresh.
- **Align the timeseries column with the source publish time.** The timeseries column must reflect when the source published the data. Otherwise, the online and offline values diverge, because the online store joins at the trigger time while offline reads join at the timeseries time.
- **Set the window duration to a multiple of the publish cadence.** If the `RollingWindow` duration is not a multiple of the source publish cadence, some values are treated as expired during offline training while they are still visible online.
