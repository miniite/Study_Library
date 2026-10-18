---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_models_with_feature_store/11_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with feature tables - Troubleshooting

[← Train models and perform batch inference with feature tables](<10_Train_models_and_perform_batch_inf.md>) · [overview ↑](<_index.md>) · section 11/11 of [Train models with feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Train models and run batch inference using Databricks Feature Store or the legacy Workspace Feature Store, using FeatureLookup and create\_training\_set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Error message: `Could not find lookup key columns ... required by FeatureLookups.`**

or

**Error message: `Unable to join feature table '...' because timestamp lookup key '...' not found in DataFrame.`**

The `create_training_set` call failed because a primary key or timestamp key is missing in the training DataFrame. The training DataFrame must contain all lookup keys and timestamp lookup keys from the set of feature lookups.

## Example notebooks

The basic notebook shows how to create a feature table, use it to train a model, and run batch scoring using automatic feature lookup. It also shows the Feature Engineering UI, which you can use to search for features and understand how features are created and used.

#### Basic Feature Engineering in Unity Catalog example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-with-uc-basic-example.html)

The taxi example notebook illustrates the process of creating features, updating them, and using them for model training and batch inference.

#### Feature Engineering in Unity Catalog taxi example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-with-uc-taxi-example.html)
