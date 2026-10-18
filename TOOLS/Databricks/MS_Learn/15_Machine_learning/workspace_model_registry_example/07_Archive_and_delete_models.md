---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry_example/07_Archive_and_delete_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry example - Archive and delete models

[← Create a new model version](<06_Create_a_new_model_version.md>) · [overview ↑](<_index.md>) · section 7/7 of [Workspace Model Registry example](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to use the Workspace MLflow Model Registry to build a machine learning application that forecasts the daily power output of a wind farm.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example](https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a model version is no longer being used, you can archive it or delete it. You can also delete an entire registered model; this removes all of its associated model versions.

### Archive `Version 1` of the power forecasting model

Archive `Version 1` of the power forecasting model because it is no longer being used. You can archive models in the MLflow Model Registry UI or via the MLflow API.

### Archive `Version 1` in the MLflow UI

To archive `Version 1` of the power forecasting model:

1. Open its corresponding model version page in the MLflow Model Registry UI:

   ![Transition to archived](<../../_media/stage_transition_archived_77374c_bbcaa6.png>)
2. Click the **Stage** button, select **Transition To -> Archived**:

   ![Archived stage](<../../_media/confirm_archived_transition_6b5a6b_8031cc.png>)
3. Press **OK** in the stage transition confirmation window.

   ![Archived model version](<../../_media/stage_archived_ebd6be_8e5109.png>)

#### Archive `Version 1` using the MLflow API

The following code uses the `MlflowClient.update_model_version()` function to archive `Version 1` of the power forecasting model.

```python
from mlflow.tracking.client import MlflowClient

client = MlflowClient()
client.transition_model_version_stage(
  name=model_name,
  version=1,
  stage="Archived",
)
```

#### Delete `Version 1` of the power forecasting model

You can also use the MLflow UI or MLflow API to delete model versions.

Warning

Model version deletion is permanent and cannot be undone.

##### Delete `Version 1` in the MLflow UI

To delete `Version 1` of the power forecasting model:

1. Open its corresponding model version page in the MLflow Model Registry UI.

   ![Delete model version](<../../_media/delete_version_ee1b9e_ffd7a7.png>)
2. Select the drop-down arrow next to the version identifier and click **Delete**.

##### Delete `Version 1` using the MLflow API

```python
client.delete_model_version(
   name=model_name,
   version=1,
)
```

##### Delete the model using the MLflow API

You must first transition all remaining model version stages to **None** or **Archived**.

```python
from mlflow.tracking.client import MlflowClient

client = MlflowClient()
client.transition_model_version_stage(
  name=model_name,
  version=2,
  stage="Archived",
)
```

```python
client.delete_registered_model(name=model_name)
```

## Notebook

#### MLflow Model Registry example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-model-registry-example.html)
