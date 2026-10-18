---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/01_Create_or_register_a_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Create or register a model

[← overview](<_index.md>) · [Quota limits →](<02_Quota_limits.md>) · section 1/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create or register a model using the UI, or [register a model using the API](#register-model-api).

### Create or register a model using the UI

There are two ways to register a model in the Workspace Model Registry. You can register an existing model that has been logged to MLflow, or you can create and register a new, empty model and then assign a previously logged model to it.

#### Register an existing logged model from a notebook

1. In the Workspace, identify the MLflow run containing the model you want to register.

   1. Click the **Experiment** icon ![Experiment icon](<../../_media/experiment_056531_e91b29.png>) in the notebook's right sidebar.

      ![Notebook toolbar](<../../_media/notebook_toolbar_d8270a_8edad1.png>)
   2. In the Experiment Runs sidebar, click the ![External Link](<../../_media/external_link_e1f567_81effc.png>) icon next to the date of the run. The MLflow Run page displays. This page shows details of the run including parameters, metrics, tags, and list of artifacts.
2. In the Artifacts section, click the directory named **xxx-model**.

   ![Register model](<../../_media/register_model_60277b_336b9b.png>)
3. Click the **Register Model** button at the far right.
4. In the dialog, click in the **Model** box and do one of the following:

   - Select **Create New Model** from the drop-down menu. The **Model Name** field appears. Enter a model name, for example `scikit-learn-power-forecasting`.
   - Select an existing model from the drop-down menu.

   ![Create new model](<../../_media/create_model_409958_c22c1d.png>)
5. Click **Register**.

   - If you selected **Create New Model**, this registers a model named `scikit-learn-power-forecasting`, copies the model into a secure location managed by the Workspace Model Registry, and creates a new version of the model.
   - If you selected an existing model, this registers a new version of the selected model.

   After a few moments, the **Register Model** button changes to a link to the new registered model version.

   ![Select newly created model](<../../_media/registered_model_version_4fc0a0_831610.png>)
6. Click the link to open the new model version in the Workspace Model Registry UI. You can also find the model in the Workspace Model Registry by clicking ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models** in the sidebar.

#### Create a new registered model and assign a logged model to it

You can use the Create Model button on the registered models page to create a new, empty model and then assign a logged model to it. Follow these steps:

1. On the registered models page, click **Create Model**. Enter a name for the model and click **Create**.
2. Follow Steps 1 through 3 in [Register an existing logged model from a notebook](#register-an-existing-logged-model-from-a-notebook).
3. In the Register Model dialog, select the name of the model you created in Step 1 and click **Register**. This registers a model with the name you created, copies the model into a secure location managed by the Workspace Model Registry, and creates a model version: `Version 1`.

   After a few moments, the MLflow Run UI replaces the Register Model button with a link to the new registered model version. You can now select the model from the **Model** drop-down list in the Register Model dialog on the **Experiment Runs** page. You can also register new versions of the model by specifying its name in API commands like [Create ModelVersion](https://mlflow.org/docs/latest/rest-api.html#create-modelversion).

### Register a model using the API

There are three programmatic ways to register a model in the Workspace Model Registry. All methods copy the model into a secure location managed by the Workspace Model Registry.

- To log a model and register it with the specified name during an MLflow experiment, use the `mlflow.<model-flavor>.log_model(...)` method. If a registered model with the name doesn't exist, the method registers a new model, creates Version 1, and returns a `ModelVersion` MLflow object. If a registered model with the name exists already, the method creates a new model version and returns the version object.

  ```python
  with mlflow.start_run(run_name=<run-name>) as run:
    ...
    mlflow.<model-flavor>.log_model(<model-flavor>=<model>,
      artifact_path="<model-path>",
      registered_model_name="<model-name>"
    )
  ```
- To register a model with the specified name after all your experiment runs complete and you have decided which model is most suitable to add to the registry, use the `mlflow.register_model()` method. For this method, you need the run ID for the `mlruns:URI` argument. If a registered model with the name doesn't exist, the method registers a new model, creates Version 1, and returns a `ModelVersion` MLflow object. If a registered model with the name exists already, the method creates a new model version and returns the version object.

  ```python
  result=mlflow.register_model("runs:<model-path>", "<model-name>")
  ```
- To create a new registered model with the specified name, use the MLflow Client API `create_registered_model()` method. If the model name exists, this method throws an `MLflowException`.

  ```python
  client = MlflowClient()
  result = client.create_registered_model("<model-name>")
  ```

You can also register a model with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and [databricks\_mlflow\_model](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/mlflow_model).
