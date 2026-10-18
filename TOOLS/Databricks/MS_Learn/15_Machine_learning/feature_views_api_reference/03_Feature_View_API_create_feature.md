---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/03_Feature_View_API_create_feature"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Feature View API - `create_feature()`

[← Feature View API - `Feature` constructor and `register_feature()`](<02_Feature_View_API_Feature_construct.md>) · [Feature View API - `delete_feature()` →](<04_Feature_View_API_delete_feature.md>) · section 3/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`FeatureEngineeringClient.create_feature()` validates, constructs, and immediately registers a feature in Unity Catalog in a single step. Use this when you don't need to experiment with the feature locally first.

```python
FeatureEngineeringClient.create_feature(
    source: DataSource,                                    # Required: DeltaTableSource, StreamSource, RequestSource, or FeatureViewSource
    function: Union[AggregationFunction, ColumnSelection, CustomUDF], # Required for all features
    catalog_name: str,                                     # Required: The catalog name for the feature
    schema_name: str,                                      # Required: The schema name for the feature
    entity: Optional[List[str]] = None,                    # Required for DeltaTableSource and StreamSource
    timeseries_column: Optional[str] = None,               # Required for DeltaTableSource and StreamSource
    name: Optional[str] = None,                            # Optional: Feature name (auto-generated if omitted)
    description: Optional[str] = None,                     # Optional: Feature description
) -> Feature
```

**Parameters:**

- `source`: The data source used in feature computation (`DeltaTableSource`, `StreamSource`, `RequestSource`, or `FeatureViewSource`).
- `function`: An `AggregationFunction` that bundles an operator and a time window, `ColumnSelection("column_name")` for pass-through features, or `CustomUDF` for row-wise transformations. See [Supported functions](#supported-functions) for compatible source types.
- `catalog_name`: The Unity Catalog catalog name for the feature.
- `schema_name`: The Unity Catalog schema name for the feature.
- `entity`: List of column names that define the aggregation or lookup keys (primary keys). Required for `DeltaTableSource` and `StreamSource`. For example, `["user_id"]` aggregates or looks up per user. Omit for `RequestSource` and `FeatureViewSource`.
- `timeseries_column`: The timestamp column used for time window aggregation or latest-value selection. Required for `DeltaTableSource` and `StreamSource`. Omit for `RequestSource` and `FeatureViewSource`.
- `name`: Optional feature name. If omitted, auto-generated from the input column, function, and window (for example, `amount_avg_rolling_7d`).
- `description`: Optional description of the feature.

**Returns:** A validated Feature instance

**Raises:** ValueError if any validation fails
