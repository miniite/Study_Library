---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_store_integration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/feature-store-integration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML Feature Store integration

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/feature-store-integration)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to integrate Databricks Feature Store tables into your AutoML experiments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/feature-store-integration](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/feature-store-integration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AutoML can augment the original input dataset with features from [feature tables in Unity Catalog](<feature_store/_index.md>) or in the [legacy Workspace Feature Store](<workspace_feature_store.md>).

## Requirements

- Classification and regression experiments require Databricks Runtime 11.3 LTS ML and above.
- Forecasting experiments require Databricks Runtime 12.2 LTS ML and above.

## Select a feature table using the AutoML UI

After configuring your AutoML experiment, you can select a features table using the following steps:

1. Click **Join features (optional)**.

   ![Select Join features button](<../_media/automl_join_features_a1c483_99ee98.png>)
2. On the **Join additional features** page, select a feature table in the **Feature Table** field.
3. For each **Feature table primary key**, select the corresponding lookup key. The lookup key should be a column in the training dataset you provided for your AutoML experiment.
4. For [time series feature tables](<time_series/_index.md>), select the corresponding timestamp lookup key. Similarly, the timestamp lookup key should be a column in the training dataset you provided for your AutoML experiment.

   ![Select primary key and lookup tables](<../_media/automl_feature_store_lookup_key_a74205_d91922.png>)
5. To add more feature tables, click **Add another feature table** and repeat the above steps.

## Use feature tables with the AutoML API

To use existing feature tables set the `feature_store_lookups` parameter in your [AutoML run specification](<regression_train_api.md>).

```python
feature_store_lookups = [
  {
     "table_name": "example.trip_pickup_features",
     "lookup_key": ["pickup_zip", "rounded_pickup_datetime"],
  },
  {
      "table_name": "example.trip_dropoff_features",
     "lookup_key": ["dropoff_zip", "rounded_dropoff_datetime"],
  }
]
```

The following notebook shows how to join feature tables to your training dataset for use with AutoML.

#### AutoML experiment using feature tables notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/automl-feature-store-example.html)
