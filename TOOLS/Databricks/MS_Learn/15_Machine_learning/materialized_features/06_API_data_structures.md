---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/06_API_data_structures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - API data structures

[← Permissions](<05_Permissions.md>) · [Background resource cleanup →](<07_Background_resource_cleanup.md>) · section 6/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### `OfflineStoreConfig`

Configuration for the offline store where materialized features will be written. When `materialize_features` is called, the feature store backend creates tables using this prefix. Each pipeline run materializes the latest feature values to the table according to materialization schedule.

```python
OfflineStoreConfig(
    catalog_name: str,        # Catalog name for the offline table where materialized features will be stored
    schema_name: str,         # Schema name for the offline table
    table_name_prefix: str    # Table name prefix for the offline table. The pipeline may create multiple tables with this prefix, each updated at different cadences
)
```

```python
from databricks.feature_engineering.entities import OfflineStoreConfig

offline_store = OfflineStoreConfig(
    catalog_name="main",
    schema_name="feature_store",
    table_name_prefix="customer_features"
)
```

### `OnlineStoreConfig`

Configuration for the online store, which stores features used by model serving. Materialization creates Delta tables with the `catalog.schema.table_name_prefix`, and streams the tables to the Online Feature Store with the same name.

```python
from databricks.feature_engineering.entities import OnlineStoreConfig

online_store = OnlineStoreConfig(
    catalog_name="main",
    schema_name="feature_store",
    table_name_prefix="customer_features_serving",
    online_store_name="customer_features_store"
)
```

### `MaterializedFeature`

Represents a Feature View that has been materialized, that is, that has a precomputed representation available in Unity Catalog. There are separate materialized features for the offline table and online table. Typically, users will not instantiate a `MaterializedFeature` directly.

### API function calls

### `materialize_features()`

Materializes a list of Feature Views into either an offline Delta table or to an Online Feature Store. Features must be registered in Unity Catalog before calling this function (for example, using `create_feature` or `register_feature`). Locally constructed features that have not been registered will not work.

```python
FeatureEngineeringClient.materialize_features(
    *,                                                                     # Arguments are keyword-only
    features: List[Feature],                                               # List of Feature Views to materialize
    offline_config: Optional[OfflineStoreConfig] = None,                   # Offline store config (aggregation features only)
    online_config: Optional[OnlineStoreConfig] = None,                     # Online store config
    trigger: Union[CronSchedule, TableTrigger, StreamingMode],             # Materialization trigger
    tags: Optional[Dict[str, str]] = None,                                 # Custom tags for cost attribution
    budget_policy_id: Optional[str] = None,                                # Serverless usage policy for cost attribution
) -> List[MaterializedFeature]:
```

The method returns a list of materialized features, which contain metadata about when feature values are updated and the Unity Catalog tables where features are materialized.

If both an `OnlineStoreConfig` and an `OfflineStoreConfig` are provided, then two materialized features are returned per feature provided, one for each type of store.

The `trigger` parameter controls when the materialization pipeline runs:

- **`CronSchedule`**: Runs on a schedule derived from the feature timing or on a caller-provided Quartz cron schedule. Supported for batch aggregation features (`AggregationFunction` from `DeltaTableSource`).
- **`TableTrigger`**: Runs when the upstream Delta table receives a commit. Supported for `ColumnSelection` features and aggregation features (`AggregationFunction`) backed by a `DeltaTableSource`. For aggregation features, the pipeline is throttled to run at most once per half the feature's granularity (the slide duration for a sliding window, or the window length for a tumbling window), capped at 1 hour and never more often than every 5 minutes. For example, at most once every 30 minutes for a 1-hour granularity, or at most once an hour for a granularity of 2 hours or more. The interval is measured from the previous run, so a commit that arrives after it elapses still triggers a run promptly.
- **`StreamingMode`**: Runs as a continuous streaming pipeline. Required for features backed by a `StreamSource`.

You cannot mix features that require different trigger types in a single `materialize_features` call. Issue separate calls instead.

To attribute the cost of a materialization, pass `tags`, `budget_policy_id`, or both. Azure Databricks applies them to the job or pipeline it creates, so its spend carries your attribution in the billable usage system table. Both are applied at creation, so attributing an existing materialization differently means creating a new one. `budget_policy_id` takes the ID of a serverless usage policy. To create one and get its ID, see  [Create a serverless usage policy](<../../25_Administration/budget_policies.md#create-usage-policy>). For the tag limits, the resources each value reaches, and how to query the attributed spend, see [Feature Store cost management](<../cost_management/_index.md>).

#### Materialize to offline store

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    CronSchedule, OfflineStoreConfig,
)

fe = FeatureEngineeringClient()

materialized = fe.materialize_features(
    features=features,
    offline_config=OfflineStoreConfig(
        catalog_name="main",
        schema_name="feature_store",
        table_name_prefix="customer_features"
    ),
    trigger=CronSchedule(
        quartz_cron_expression="0 0 * * * ?",  # Hourly
        timezone_id="UTC",
    ),
)
```

#### Materialize to online store

Note

To materialize most aggregation features to an online store, you must also materialize to an offline store. Both `offline_config` and `online_config` are required. The `online_store_name` must reference an existing Online Feature Store. For instructions on creating one, see [Databricks Online Feature Stores](<../online_feature_store/_index.md>).

`ColumnSelection` features do not require an `OfflineStoreConfig`. See [ColumnSelection materialization](#columnselection-materialization).

The batch `Last` with `RollingWindow` special case is also online-only. See [Materialize freshness-bounded latest values](#last-rolling-window-materialization).

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    CronSchedule, OfflineStoreConfig, OnlineStoreConfig,
)

fe = FeatureEngineeringClient()

materialized = fe.materialize_features(
    features=features,
    offline_config=OfflineStoreConfig(
        catalog_name="main",
        schema_name="feature_store",
        table_name_prefix="customer_features"
    ),
    online_config=OnlineStoreConfig(
        catalog_name="main",
        schema_name="feature_store",
        table_name_prefix="customer_features_serving",
        online_store_name="customer_features_store"
    ),
    trigger=CronSchedule(
        quartz_cron_expression="0 0 * * * ?",  # Hourly
        timezone_id="UTC",
    ),
)
```

#### Materialize streaming features

Streaming features can only be materialized to online stores; the `offline_config` parameter is not supported. Offline materialization is not supported because streaming features require a real-time pipeline to ensure sub-second freshness. For offline training or evaluation, the feature engineering client will recompute the feature values based on each data point evaluated.

Streaming features cannot be mixed with batch features in the same `materialize_features` call.

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    OnlineStoreConfig, StreamingMode,
)

fe = FeatureEngineeringClient()

materialized = fe.materialize_features(
    features=[streaming_feature],
    online_config=OnlineStoreConfig(
        catalog_name="my_catalog",
        schema_name="my_schema",
        table_name_prefix="streaming_features_serving",
        online_store_name="feature_store_online"
    ),
    trigger=StreamingMode(),
)
```

### `list_materialized_features()`

Returns the materializations of a single feature, identified by its full name. `feature_name` is required and keyword-only. To review the materializations across many features, first list the features in a catalog or schema, then call `list_materialized_features` on each feature returned.

By default, a maximum of 100 materializations are returned. You can change this limit using the `max_results` parameter.

```python
FeatureEngineeringClient.list_materialized_features(
    *,                                      # Arguments are keyword-only
    feature_name: str,                      # Required: full name of the feature whose materializations to list
    max_results: int = 100,                 # Maximum number of materializations to return
) -> List[MaterializedFeature]:
```

### `delete_materialized_feature()`

Before deleting a materialized feature, remove or update any models or feature specs that reference the feature.

Deletes a materialized feature. The feature to pass depends on the feature type:

- **Aggregation features**: Pass the offline materialized feature. If there is an online materialized feature for the same feature, both are deleted. For an online-only batch `Last` feature with a `RollingWindow`, pass the online materialized feature.
- **`ColumnSelection` features**: Pass the online materialized feature. `ColumnSelection` features are materialized only to the online store (see [ColumnSelection materialization](#columnselection-materialization)), so there is no paired offline feature.

As part of materialization, features are grouped together by data source and aggregation window for efficiency. `ColumnSelection` features have no aggregation window, so they are grouped only by data source. The materialization pipeline, offline table, and online table are not deleted until all grouped features have been deleted. When the last materialized feature in a group is deleted, the feature store schedules the associated resources for automatic cleanup by a background process. See [Background resource cleanup](#background-resource-cleanup).

To clean up materialized features, look at the table associated with a materialized feature. Each feature in the table (one per column) must be deleted before compute and Delta table resources are cleaned up.

Use `list_materialized_features()` to get the `materialized_feature` argument.

```python
FeatureEngineeringClient.delete_materialized_feature(
    materialized_feature: MaterializedFeature,  # Required: The materialized feature to delete
) -> None
```

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()

feature_names = [
    "main.feature_store.amount_sum_sliding_7d_1d",
    "main.feature_store.amount_sum_sliding_30d_1d",
    "main.feature_store.transaction_count_sliding_7d_1d",
    "main.feature_store.latest_transaction_amount",
    "main.feature_store.latest_user_tier",
]

for name in feature_names:
    mfs = fe.list_materialized_features(feature_name=name)   # required, keyword-only
    offline = [mf for mf in mfs if not mf.is_online]
    for mf in (offline or mfs):
        fe.delete_materialized_feature(materialized_feature=mf)
    fe.delete_feature(full_name=name)
```
