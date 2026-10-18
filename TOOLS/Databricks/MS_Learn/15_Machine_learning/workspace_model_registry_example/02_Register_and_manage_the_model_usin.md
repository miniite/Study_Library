---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry_example/02_Register_and_manage_the_model_usin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry example - Register and manage the model using the MLflow UI

[← Load dataset, train model, and track with MLflow Tracking](<01_Load_dataset_train_model_and_track.md>) · [Register and manage the model using the MLflow API →](<03_Register_and_manage_the_model_usin.md>) · section 2/7 of [Workspace Model Registry example](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to use the Workspace MLflow Model Registry to build a machine learning application that forecasts the daily power output of a wind farm.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example](https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### In this section:

- [Create a new registered model](#create-a-new-registered-model)
- [Explore the Model Registry UI](#explore-the-model-registry-ui)
- [Add model descriptions](#add-model-descriptions)
- [Transition a model version](#transition-a-model-version)

### Create a new registered model

1. Navigate to the MLflow Experiment Runs sidebar by clicking the **Experiment** icon ![Experiment icon](<../../_media/experiment_056531_e91b29.png>) in the Azure Databricks notebook's right sidebar.

   ![Runs sidebar](<../../_media/notebook_toolbar_d8270a_8edad1.png>)
2. Locate the MLflow Run corresponding to the TensorFlow Keras model training session, and open it in the MLflow Run UI by clicking the **View Run Detail** icon.
3. In the MLflow UI, scroll down to the **Artifacts** section and click the directory named **model**. Click the **Register Model** button that appears.

   ![Register model](<../../_media/mlflow_ui_register_model_f6c4da_5b70fa.png>)
4. Select **Create New Model** from the drop-down menu, and input the following model name: `power-forecasting-model`.
5. Click **Register**. This registers a new model called `power-forecasting-model` and creates a new model version: `Version 1`.

   ![New model version](<../../_media/register_model_confirm_c6dea2_310cfc.png>)

   After a few moments, the MLflow UI displays a link to the new registered model. Follow this link to open the new model version in the MLflow Model Registry UI.

### Explore the Model Registry UI

The model version page in the MLflow Model Registry UI provides information about `Version 1` of the registered forecasting model, including its author, creation time, and its current stage.

![Model version page](<../../_media/registry_version_page_c365f2_1d4bd3.png>)

The model version page also provides a **Source Run** link, which opens the MLflow Run that was used to create the model in the MLflow Run UI. From the MLflow Run UI, you can access the **Source** notebook link to view a snapshot of the Azure Databricks notebook that was used to train the model.

![Source run](<../../_media/source_run_link_17b44c_12b1d6.png>)

![Source notebook](<../../_media/source_notebook_link_1c748e_57baa8.png>)

To navigate back to the MLflow Model Registry, click ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models** in sidebar.

The resulting MLflow Model Registry home page displays a list of all the registered models in your Azure Databricks workspace, including their versions and stages.

Click the **power-forecasting-model** link to open the registered model page, which displays all of the versions of the forecasting model.

### Add model descriptions

You can add descriptions to registered models and model versions. Registered model descriptions are useful for recording information that applies to multiple model versions (e.g., a general overview of the modeling problem and dataset). Model version descriptions are useful for detailing the unique attributes of a particular model version (e.g., the methodology and algorithm used to develop the model).

1. Add a high-level description to the registered power forecasting model. Click the ![Edit Icon](<../../_media/edit_icon_f2a7d2_b3efac.png>) icon and enter the following description:

   ```
   This model forecasts the power output of a wind farm based on weather data. The weather data consists of three features: wind speed, wind direction, and air temperature.
   ```

   ![Add model description](<../../_media/model_description_d22c54_a3449f.png>)
2. Click **Save**.
3. Click the **Version 1** link from the registered model page to navigate back to the model version page.
4. Click the ![Edit Icon](<../../_media/edit_icon_f2a7d2_b3efac.png>) icon and enter the following description:

   ```
   This model version was built using TensorFlow Keras. It is a feed-forward neural network with one hidden layer.
   ```

   ![Add model version description](<../../_media/model_version_description_c160ee_7b4eb7.png>)
5. Click **Save**.

### Transition a model version

The MLflow Model Registry defines several model stages: **None**, **Staging**, **Production**, and `Archived`. Each stage has a unique meaning. For example, **Staging** is meant for model testing, while **Production** is for models that have completed the testing or review processes and have been deployed to applications.

1. Click the **Stage** button to display the list of available model stages and your available stage transition options.
2. Select **Transition to -> Production** and press **OK** in the stage transition confirmation window to transition the model to **Production**.

   ![Transition to production](<../../_media/stage_transition_prod_7709b9_ddd71c.png>)

   After the model version is transitioned to **Production**, the current stage is displayed in the UI, and an entry is added to the activity log to reflect the transition.

   ![Production stage](<../../_media/stage_production_463841_98ea9b.png>)

   ![Model version activity](<../../_media/activity_production_1447f4_fbf5d9.png>)

The MLflow Model Registry allows multiple model versions to share the same stage. When referencing a model by stage, the Model Registry uses the latest model version (the model version with the largest version ID). The registered model page displays all of the versions of a particular model.

![Registered model page](<../../_media/model_registry_versions_17ac0e_e8f9b4.png>)
