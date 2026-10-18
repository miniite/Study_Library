---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow3_ml_workflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow3-ml-workflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 traditional ML workflow

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow3-ml-workflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Example notebook to step you through the MLflow 3 workflow for a traditional ML model, illustrated with screenshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow3-ml-workflow](https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow3-ml-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Example notebook

The example notebook runs a model training job, which is tracked as an MLflow Run, to produce a trained model, which is tracked as an [MLflow Logged Model](<logged_model/_index.md>).

#### MLflow 3 traditional ML model notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow3-ml-example.html)

## Explore model parameters and performance using the MLflow UI

To explore the model in the MLflow UI:

1. Click **Experiments** in the workspace sidebar.
2. Find your experiment in the experiments list. You can select the **Only my experiments** checkbox or use the **Filter experiments** search box to filter the list of experiments.
3. Click the name of your experiment. The **Runs** page opens. The experiment contains two MLflow runs, one used to train the model and one used to evaluate the model.

   ![MLflow 3 runs tab showing training and test runs.](<../_media/mlflow3_ml_runs_a9788f_dc9850.png>)
4. Click the **Models** tab. The `LoggedModel` (`elasticnet`) is tracked on this screen. You can see all of the parameters and metadata, as well as all of the metrics linked from the training and evaluation runs.

   ![MLflow 3 models tab showing trained model with metrics and parameters.](<../_media/mlflow3_ml_models_198aba_ec3831.png>)
5. Click the model name to display the model page, which contains information like the model's parameters and metrics, as well as details such as its source run, relevant datasets, and model versions registered in Unity Catalog.

   ![MLflow 3 model details page.](<../_media/mlflow3_logged_model_c6521a_ba34f1.png>)
6. The notebook registers the model to Unity Catalog. As a result, all model parameters and performance data are available on the model version page in Catalog Explorer. You can get to this page directly by clicking on the model version from the MLflow model page. Clicking on the model ID and source run here will bring you back to the MLflow model and run pages respectively.

   ![Model version page in Catalog Explorer.](<../_media/mlflow3_model_version_page_194c0c_a6eaff.png>)

## What's the difference between the **Models** tab on the MLflow experiment page and the model version page in Catalog Explorer?

The **Models** tab of the [experiment page](<experiments/_index.md>) and the model version page in [Catalog Explorer](<manage_model_lifecycle/_index.md>) show similar information about the model. The two views have different roles in the model development and deployment lifecycle.

- The **Models** tab of the experiment page presents the results of logged models from an experiment on a single page. The [Charts tab](<visualize_runs.md>) on this page provides visualizations to help you compare models and select the model versions to register to Unity Catalog for possible deployment.
- In Catalog Explorer, the model version page provides an overview of all model performance and evaluation results. This page shows model parameters, metrics, and traces across all linked environments including different workspaces, endpoints, and experiments. This is useful for monitoring and deployment, and works especially well with [deployment jobs](<deployment_job/_index.md>). The evaluation task in a deployment job creates additional metrics that appear on this page. The approver for the job can then review this page to assess whether to approve the model version for deployment.

## Additional resources

To learn more about `LoggedModel` tracking introduced in MLflow 3, see the following article:

- [Track and compare models using MLflow Logged Models](<logged_model/_index.md>).

To learn more about using MLflow 3 with deep learning workflows, see the following article:

- [MLflow 3 deep learning workflow](<../04_Get_started_tutorials/mlflow3_dl_workflow.md>).
