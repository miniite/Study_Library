---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/on_demand_features/01_What_are_on_demand_features_Workfl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# On-demand feature computation - What are on-demand features? + Workflow

[← overview](<_index.md>) · [Create a Python UDF →](<02_Create_a_Python_UDF.md>) · section 1/5 of [On-demand feature computation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Compute on-demand features at inference time in Databricks Feature Store using Python UDFs governed by Unity Catalog, for both training and real-time serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are on-demand features?

“On-demand” refers to features whose values are not known ahead of time, but are calculated at the time of inference. In Azure Databricks, you use [Python user-defined functions (UDFs)](<../../23_Developers/unity_catalog/_index.md>) to specify how to calculate on-demand features. These functions are governed by Unity Catalog and discoverable through [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>).

The following workflow uses `FeatureFunction` and `FeatureLookup`. To compute features on-demand, you specify a Python user-defined function (UDF) that describes how to calculate the feature values.

- During training, you provide this function and its input bindings in the `feature_lookups` parameter of the `create_training_set` API.
- You must log the trained model using the Feature Store method `log_model`. This ensures that the model automatically evaluates on-demand features when it is used for inference.
- For batch scoring, the `score_batch` API automatically calculates and returns all feature values, including on-demand features.
- When you serve a model with [Model Serving](<../model_serving/_index.md>), the model automatically uses the Python UDF to compute on-demand features for each scoring request.

### Use on-demand computation with Feature Views

For Feature Views, define a feature with [`CustomUDF`](<../feature_views_api_reference/06_Feature_View_API_Supported_functio.md#customudf>) instead of a `FeatureFunction`. Use a [`RequestSource`](<../feature_views_api_reference/_index.md>) for request-time inputs or a [`FeatureViewSource`](<../feature_views_api_reference/_index.md>) for inputs from other features. Pass `Feature` objects through the `features` parameter of `create_training_set` or `create_feature_spec`.

For a training example that resolves upstream features and computes a derived margin feature, see [Train with FeatureViewSource features](<../train_with_declarative_features/_index.md>). For online serving, see [Serve CustomUDF features and their dependencies](<../serve_declarative_features/_index.md>).
