---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_models_with_feature_store"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with feature tables

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Train models and run batch inference using Databricks Feature Store or the legacy Workspace Feature Store, using FeatureLookup and create\_training\_set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To train a model using Databricks Feature Store or the legacy Workspace Feature Store, you first create a training dataset that defines the features to use and how to join them. When you then train the model, it retains references to those features.

When you train a model using Feature Engineering in Unity Catalog, you can view the model's lineage in Catalog Explorer. Tables and functions that were used to create the model are automatically tracked and displayed. See [Feature governance and lineage](<../lineage.md>).

When you use the model for inference, you can choose to have it retrieve feature values from the feature store. You can also serve the model with [Model Serving](<../model_serving/_index.md>) and it will automatically lookup features [published to online stores](<../online_feature_store/_index.md>). Feature store models are also compatible with the [MLflow pyfunc interface](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html), so you can use MLflow to perform batch inference with feature tables.

If your model uses environment variables, learn more about how to use them when serving the model online at [Configure access to resources from model serving endpoints](<../store_env_variable_model_serving/_index.md>).

A model can use at most 50 tables and 100 functions for training.

## Sections (read in order)

1. [Create a training dataset](<01_Create_a_training_dataset.md>)
2. [Create a training dataset - Feature Engineering in Unity Catalog](<02_Create_a_training_dataset_Feature.md>)
3. [Create a training dataset - Workspace Feature Store](<03_Create_a_training_dataset_Workspac.md>)
4. [Create a training dataset - Create a TrainingSet when lookup keys do not match the primary keys](<04_Create_a_training_dataset_Create_a.md>)
5. [Create a training dataset - Create a TrainingSet containing two features with the same name from different feature tables](<05_Create_a_training_dataset_Create_a.md>)
6. [Create a training dataset - Create a TrainingSet using the same feature multiple times](<06_Create_a_training_dataset_Create_a.md>)
7. [Create a training dataset - Create a TrainingSet for unsupervised machine learning models](<07_Create_a_training_dataset_Create_a.md>)
8. [Create a training dataset - Create a TrainingSet when using a view as a feature table](<08_Create_a_training_dataset_Create_a.md>)
9. [Create a training dataset - Create a training set with default values](<09_Create_a_training_dataset_Create_a.md>)
10. [Train models and perform batch inference with feature tables](<10_Train_models_and_perform_batch_inf.md>)
11. [Troubleshooting](<11_Troubleshooting.md>)
