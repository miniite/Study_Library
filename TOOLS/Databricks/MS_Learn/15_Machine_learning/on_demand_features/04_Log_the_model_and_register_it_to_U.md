---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/on_demand_features/04_Log_the_model_and_register_it_to_U"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# On-demand feature computation - Log the model and register it to Unity Catalog

[← Train a model using on-demand features](<03_Train_a_model_using_on_demand_feat.md>) · [Notebook examples: On-demand features →](<05_Notebook_examples_On_demand_featur.md>) · section 4/5 of [On-demand feature computation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Compute on-demand features at inference time in Databricks Feature Store using Python UDFs governed by Unity Catalog, for both training and real-time serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Models packaged with feature metadata can be [registered to Unity Catalog](<../manage_model_lifecycle/_index.md>). The feature tables used to create the model must be stored in Unity Catalog.

To ensure that the model automatically evaluates on-demand features when it is used for inference, you must set the registry URI and then log the model, as follows:

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")

fe.log_model(
    model=model,
    artifact_path="main.default.model",
    flavor=mlflow.sklearn,
    training_set=training_set,
    registered_model_name="main.default.recommender_model"
)
```

If the Python UDF that defines the on-demand features imports any Python packages, you must specify these packages using the argument `extra_pip_requirements`. For example:

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")

fe.log_model(
    model=model,
    artifact_path="model",
    flavor=mlflow.sklearn,
    training_set=training_set,
    registered_model_name="main.default.recommender_model",
    extra_pip_requirements=["scikit-learn==1.20.3"]
)
```

The UDF's `ENVIRONMENT` clause configures dependencies for offline SQL execution only. It does not copy those dependencies into the online serving environment. For Feature Serving without a model, declare dependencies on the `FeatureSpec` instead. See [Add Python dependencies](<../feature_function_serving/_index.md>).

## Limitations

- For [Feature Serving endpoints](<../feature_function_serving/_index.md>), all [data types supported by Feature Store](<../feature_store/03_Supported_data_types.md#supported-data-types>) are supported as feature function output types, except `ArrayType`, `MapType`, and `StructType`. `StructType` is also not supported as a feature function input type.
- For `databricks-feature-engineering` versions below 0.14.0, the following Unity Catalog permissions are required to use a user-defined function (UDF) to create training set or to create a [Feature Serving endpoint](<../feature_function_serving/_index.md>).
  - `USE CATALOG` privilege on the `system` catalog
  - `USE SCHEMA` privilege on the `system.information_schema` schema
