---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/09_Copy_a_model_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Copy a model version

[← View and manage models in the UI](<08_View_and_manage_models_in_the_UI.md>) · [Delete a model or model version →](<10_Delete_a_model_or_model_version.md>) · section 9/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can copy a model version from one model to another in Unity Catalog.

### Copy a model version using the UI

Follow these steps:

1. From the model version page, click **Copy this version** in the upper-right corner of the UI.
2. Select a destination model from the drop down list and click **Copy**.

   ![Copy model version dialog](<../../_media/uc_copy_model_dialog_e042d3_102a6f.png>)

Copying a model can take time. To monitor progress, navigate to the destination model in Unity Catalog and refresh periodically.

### Copy a model version using the API

To copy a model version, use the MLflow's [copy\_model\_version()](https://mlflow.org/docs/latest/python_api/mlflow.client.html#mlflow.client.MlflowClient.copy_model_version) Python API:

```python
client = MlflowClient()
client.copy_model_version(
  "models:/<source-model-name>/<source-model-version>",
  "<destination-model-name>",
)
```
