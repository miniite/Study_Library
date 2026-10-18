---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/models/02_Register_models_in_the_Model_Regis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log, load, and register MLflow models - Register models in the Model Registry

[← Log and load models](<01_Log_and_load_models.md>) · [Download model artifacts →](<03_Download_model_artifacts.md>) · section 2/3 of [Log, load, and register MLflow models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to log, load and register MLflow models for model deployment. This article also includes guidance on how to log model dependencies so they are reproduced in your deployment environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/models](https://learn.microsoft.com/en-us/azure/databricks/mlflow/models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can register models in the MLflow Model Registry, a centralized model store that provides a UI and set of APIs to manage the full lifecycle of MLflow Models. For instructions on how to use the Model Registry to manage models in Databricks Unity Catalog, see [Manage model lifecycle in Unity Catalog](<../manage_model_lifecycle/_index.md>). To use the Workspace Model Registry, see [Manage model lifecycle using the Workspace Model Registry (legacy)](<../workspace_model_registry/_index.md>).

When models created with [MLflow 3](<../mlflow_3_install/_index.md>) are registered to the Unity Catalog model registry, you can view data such as parameters and metrics in one central location, across all experiments and workspaces. For information, see [Model Registry improvements with MLflow 3](<../model_registry_3.md>).

To register a model using the API, use the following command:

### MLflow 3

```python
mlflow.register_model("models:/{model_id}", "{registered_model_name}")
```

### MLflow 2.x

```python
mlflow.register_model("runs:/{run_id}/{model-path}", "{registered-model-name}")
```

## Save models to Unity Catalog volumes

To save a model locally, use `mlflow.<model-type>.save_model(model, modelpath)`. `modelpath` must be a [Unity Catalog volumes](<../../06_Data_guides/volumes/_index.md>) path. For example, if you use a Unity Catalog volumes location `/Volumes/catalog_name/schema_name/volume_name/my_project_models` to store your project work, you must use the model path `/Volumes/catalog_name/schema_name/volume_name/my_project_models`:

```python
modelpath = "/Volumes/catalog_name/schema_name/volume_name/my_project_models/model-%f-%f" % (alpha, l1_ratio)
mlflow.sklearn.save_model(lr, modelpath)
```

For MLlib models, use [ML Pipelines](https://spark.apache.org/docs/latest/ml-pipeline.html#ml-persistence-saving-and-loading-pipelines).
