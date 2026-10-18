---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/experiments/01_Create_workspace_experiment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Organize training runs with MLflow experiments - Create workspace experiment

[← overview](<_index.md>) · [Create notebook experiment →](<02_Create_notebook_experiment.md>) · section 1/4 of [Organize training runs with MLflow experiments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create and manage MLflow experiments to organize agent traces, LLM application evaluations, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments](https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to create a workspace experiment using the Azure Databricks UI. You can create a workspace experiment directly [from the workspace](#create-expt-from-workspace) or [from the Experiments page](#create-expt-from-expts-page).

You can also use the [MLflow API](https://mlflow.org/docs/latest/index.html), or the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) with [databricks\_mlflow\_experiment](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/mlflow_experiment).

For instructions on logging runs to workspace experiments, see [Log runs and models to an experiment](<../tracking/_index.md>).

### Create experiment from the workspace

1. Click ![Workspace Icon](<../../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar.
2. Navigate to the folder in which you want to create the experiment.
3. Right-click on the folder and select **Create > MLflow experiment**.
4. In the Create MLflow Experiment dialog, enter a name for the experiment and an optional artifact location. If you do not specify an artifact location, artifacts are stored in MLflow-managed artifact storage: `dbfs:/databricks/mlflow-tracking/<experiment-id>`.

   For workspaces enabled for Unity Catalog, you can also store artifacts in a Unity Catalog volume. To store artifacts in your own cloud storage, create a Unity Catalog external volume.

   To store artifacts in a Unity Catalog volume, specify a volume path of the form `dbfs:/Volumes/catalog_name/schema_name/volume_name/user/specified/path` as your MLflow experiment artifact location, either in the UI or as shown in the following code:

   ```python
   import mlflow # Storing artifacts in a volume requires MLflow 2.15.0 or above

   EXP_NAME = "/Users/first.last@databricks.com/my_experiment_name"
   CATALOG = "my_catalog"
   SCHEMA = "my_schema"
   VOLUME = "my_volume"
   ARTIFACT_PATH = f"dbfs:/Volumes/{CATALOG}/{SCHEMA}/{VOLUME}" # can be a managed or external volume

   mlflow.set_tracking_uri("databricks")
   mlflow.set_registry_uri("databricks-uc")

   if mlflow.get_experiment_by_name(EXP_NAME) is None:
       mlflow.create_experiment(name=EXP_NAME, artifact_location=ARTIFACT_PATH)
   mlflow.set_experiment(EXP_NAME)
   ```

   If your workspace is not enabled for Unity Catalog, or you do not have access to MLflow 2.15.0 or above, specify a path in this format: `dbfs:/path/to/artifacts`.

   Databricks recommends using a Unity Catalog volume for artifact storage. If neither a Unity Catalog volume nor DBFS is a suitable option, you can also store artifacts directly to Azure Data Lake Storage (not recommended). To store artifacts in Azure Data Lake Storage, specify a URI of the form `abfss://<container>@<storage-account>.dfs.core.windows.net/<path>`. Artifacts stored in Azure Data Lake Storage do not appear in the MLflow UI; you must download them using a storage client.

   Note

   When you store an artifact in a location other than MLflow-managed DBFS (default) or Unity Catalog volumes, the artifact does not appear in the MLflow UI. Models stored in locations other than these cannot be registered in Model Registry.
5. Click **Create**. The experiment details page for the new experiment appears.
6. To log runs to this experiment, call `mlflow.set_experiment()` with the experiment path. To display the experiment path, click the information icon ![information icon](<../../_media/info_icon_6e8da7_3c5e9a.png>) to the right of the experiment name. See [Log runs and models to an experiment](<../tracking/_index.md>) for details and an example notebook.

### Create experiment from the Experiments page

To create a foundation model fine-tuning, AutoML, or custom experiment, click **Experiments** or select **New > Experiment** in the left sidebar.

At the top of the page, select one of the following options to configure an experiment:

- **Foundation Model Fine-tuning**. The **Foundation Model Fine-tuning** dialog appears. For details, see [Create a training run using the Foundation Model Fine-tuning UI (EoL)](<../ui_247efd.md>).
- **Forecasting**. The **Configure Forecasting experiment** dialog appears. For details, see [Configure the AutoML experiment](<../forecasting/_index.md>).
- **Classification**. The **Configure Classification experiment** dialog appears. For details, see [Set up classification experiment with the UI](<../classification.md#setup>).
- **Regression**. The **Configure Classification experiment** dialog appears. For details, see [Set up regression experiment with the UI](<../regression.md#setup>).
- **Custom**. The **Create MLflow Experiment** dialog appears. For details, see Step 4 in [Create experiment from the workspace](#create-expt-from-workspace).
