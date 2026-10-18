---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_models_with_feature_store/09_Create_a_training_dataset_Create_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with feature tables - Create a training dataset - Create a training set with default values

[← Create a training dataset - Create a TrainingSet when using a view as a feature table](<08_Create_a_training_dataset_Create_a.md>) · [Train models and perform batch inference with feature tables →](<10_Train_models_and_perform_batch_inf.md>) · section 9/11 of [Train models with feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Train models and run batch inference using Databricks Feature Store or the legacy Workspace Feature Store, using FeatureLookup and create\_training\_set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When creating a training dataset, you can specify default values for features to handle cases where the Feature Store does not have a computed feature value for an ID.

To specify default values, use the `default_values` parameter in the `FeatureLookup`.

The following example demonstrates how to specify default values for a set of features:

```python
feature_lookups = [
    FeatureLookup(
        table_name="ml.recommender_system.customer_features",
        feature_names=[
            "membership_tier",
            "age",
            "page_views_count_30days",
        ],
        lookup_key="customer_id",
        default_values={
          "age": 18,
          "membership_tier": "bronze"
        },
    ),
]
```

If the feature columns are renamed using the `rename_outputs` parameter, `default_values` must use the renamed feature names.

```python
FeatureLookup(
  table_name = 'main.default.table',
  feature_names = ['materialized_feature_value'],
  lookup_key = 'id',
  rename_outputs={"materialized_feature_value": "feature_value"},
  default_values={
    "feature_value": 0
  }
)
```
