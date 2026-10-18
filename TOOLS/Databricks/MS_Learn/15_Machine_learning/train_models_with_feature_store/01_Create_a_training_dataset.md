---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_models_with_feature_store/01_Create_a_training_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with feature tables - Create a training dataset

[← overview](<_index.md>) · [Create a training dataset - Feature Engineering in Unity Catalog →](<02_Create_a_training_dataset_Feature.md>) · section 1/11 of [Train models with feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Train models and run batch inference using Databricks Feature Store or the legacy Workspace Feature Store, using FeatureLookup and create\_training\_set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To select specific features from a feature table for model training, you create a training dataset using the `FeatureEngineeringClient.create_training_set` (for Feature Engineering in Unity Catalog) or `FeatureStoreClient.create_training_set` (for Workspace Feature Store) API and an object called a `FeatureLookup`. A `FeatureLookup` specifies each feature to use in the training set, including the name of the feature table, the name(s) of the features, and the key(s) to use when joining the feature table with the DataFrame passed to `create_training_set`. See [Feature Lookup](<../concepts_4edb7e.md#feature-lookup>) for more information.

Use the `feature_names` parameter when you create a `FeatureLookup`.
`feature_names` takes a single feature name, a list of feature names, or None to look up all features (excluding primary keys) in the feature table at the time that the training set is created.

Note

The type and order of `lookup_key` columns in the DataFrame must match the type and order of the primary keys (excluding timestamp keys) of the reference feature table.

Timestamp columns should not be used as a `lookup_key`.

Important

`DATE` or `TIMESTAMP` columns used as primary keys must be declared as timeseries keys. If a feature table has a `DATE` or `TIMESTAMP` primary key column that is not designated as a timeseries key, calls to `create_feature_spec()`, `create_training_set()`, and `publish_table()` return an error.

To resolve this, use one of the following approaches:

- **Declare the column as a timeseries column**: If the column represents event times or observation times and you want point-in-time lookup behavior, use the `timeseries_columns` parameter when creating the table. See [Point-in-time feature joins](<../time_series/_index.md>).
- **Change the column type to `STRING`**: If the column is used as a plain lookup key for exact-match semantics (not time-based), alter the column type to `STRING` to avoid the restriction.

This article includes code examples for both versions of the syntax.

In this example, the DataFrame returned by `trainingSet.load_df` contains a column for each feature in `feature_lookups`. It preserves all columns of the DataFrame provided to `create_training_set` except those excluded using `exclude_columns`.
