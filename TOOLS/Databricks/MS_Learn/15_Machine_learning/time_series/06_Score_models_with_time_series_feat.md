---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/time_series/06_Score_models_with_time_series_feat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Point-in-time feature joins - Score models with time series feature tables

[← Set a time limit for historical feature values](<05_Set_a_time_limit_for_historical_fe.md>) · [overview ↑](<_index.md>) · section 6/6 of [Point-in-time feature joins](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Use time series feature tables in Databricks Feature Store for point-in-time correct training datasets that prevent data leakage from future feature values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you score a model trained with features from time series feature tables, Databricks Feature Store retrieves the appropriate features using point-in-time lookups with metadata packaged with the model during training. The DataFrame you provide to `FeatureEngineeringClient.score_batch` (for Feature Engineering in Unity Catalog) or `FeatureStoreClient.score_batch` (for Workspace Feature Store) must contain a timestamp column with the same name and `DataType` as the `timestamp_lookup_key` of the `FeatureLookup` provided to `FeatureEngineeringClient.create_training_set` or `FeatureStoreClient.create_training_set`.

Tip

For faster lookup performance when [Photon](<../../18_Compute/photon.md>) is enabled, pass `use_spark_native_join=True` to `FeatureEngineeringClient.score_batch`. This requires `databricks-feature-engineering` version 0.6.0 or above.

## Publish time series features to an online store

You can use `FeatureEngineeringClient.publish_table` (for Feature Engineering in Unity Catalog) or `FeatureStoreClient.publish_table` (for Workspace Feature Store) to publish time series feature tables to online stores. Databricks Feature Store publishes a snapshot of the latest feature values for each primary key in the feature table to the online store. The online store supports primary key lookup but does not support point-in-time lookup.

## Notebook example: Time series feature table

These example notebooks illustrate point-in-time lookups on time series feature tables.

Use this notebook in workspaces enabled for Unity Catalog.

#### Time series feature table example notebook (Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-time-series-example-uc.html)

The following notebook is designed for workspaces that are not enabled for Unity Catalog. It uses the Workspace Feature Store.

#### Time series feature table example notebook (workspaces not enabled for Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-time-series-example.html)
