---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/02_Feature_View_API_Feature_construct"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Feature View API - `Feature` constructor and `register_feature()`

[← Access control](<01_Access_control.md>) · [Feature View API - `create_feature()` →](<03_Feature_View_API_create_feature.md>) · section 2/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The recommended approach is to construct a `Feature` object locally and use `register_feature` to persist it to Unity Catalog. This two-step workflow lets you experiment with features (including `create_training_set`) before registering them.

```python
Feature(
    source: DataSource,                                    # Required: DeltaTableSource, StreamSource, RequestSource, or FeatureViewSource
    function: Union[AggregationFunction, ColumnSelection, CustomUDF], # Required for all features
    entity: Optional[List[str]] = None,                    # Required for DeltaTableSource and StreamSource
    timeseries_column: Optional[str] = None,               # Required for DeltaTableSource and StreamSource
    name: Optional[str] = None,                            # Optional: Feature name (auto-generated if omitted)
    description: Optional[str] = None,                     # Optional: Feature description
)
```

`FeatureEngineeringClient.register_feature()` registers a locally constructed `Feature` in Unity Catalog.

```python
FeatureEngineeringClient.register_feature(
    feature: Feature,       # Required: A Feature instance (not already registered)
    catalog_name: str,      # Required: UC catalog name
    schema_name: str,       # Required: UC schema name
) -> Feature
```

```python
from databricks.feature_engineering.entities import Feature, DeltaTableSource, AggregationFunction, Sum, RollingWindow
from datetime import timedelta

# Step 1: Construct the feature locally
feature = Feature(
    source=DeltaTableSource(catalog_name="main", schema_name="store", table_name="transactions"),
    entity=["user_id"],
    timeseries_column="transaction_time",
    function=AggregationFunction(Sum(input="amount"), RollingWindow(window_duration=timedelta(days=7))),
)

# Step 2: Register in Unity Catalog
fe = FeatureEngineeringClient()
registered_feature = fe.register_feature(
    feature=feature,
    catalog_name="main",
    schema_name="store",
)
```
