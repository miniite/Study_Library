---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_models_with_feature_store/07_Create_a_training_dataset_Create_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with feature tables - Create a training dataset - Create a TrainingSet for unsupervised machine learning models

[← Create a training dataset - Create a TrainingSet using the same feature multiple times](<06_Create_a_training_dataset_Create_a.md>) · [Create a training dataset - Create a TrainingSet when using a view as a feature table →](<08_Create_a_training_dataset_Create_a.md>) · section 7/11 of [Train models with feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Train models and run batch inference using Databricks Feature Store or the legacy Workspace Feature Store, using FeatureLookup and create\_training\_set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set `label=None` when creating a TrainingSet for unsupervised learning models. For example, the following TrainingSet can
be used to cluster different customers into groups based on their interests:

#### Feature Engineering in Unity Catalog

```python
feature_lookups = [
    FeatureLookup(
      table_name='ml.recommender_system.customer_features',
      feature_names=['interests'],
      lookup_key='customer_id',
    ),
  ]

fe = FeatureEngineeringClient()
with mlflow.start_run():
  training_set = fe.create_training_set(
    df=df,
    feature_lookups=feature_lookups,
    label=None,
    exclude_columns=['customer_id']
  )

  training_df = training_set.load_df()
```

#### Workspace Feature Store

```python
feature_lookups = [
    FeatureLookup(
      table_name='recommender_system.customer_features',
      feature_names=['interests'],
      lookup_key='customer_id',
    ),
  ]

fs = FeatureStoreClient()
with mlflow.start_run():
  training_set = fs.create_training_set(
    df=df,
    feature_lookups=feature_lookups,
    label=None,
    exclude_columns=['customer_id']
  )

  training_df = training_set.load_df()
```
