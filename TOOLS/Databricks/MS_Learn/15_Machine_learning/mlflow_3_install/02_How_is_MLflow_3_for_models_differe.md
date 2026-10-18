---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow_3_install/02_How_is_MLflow_3_for_models_differe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow-3-install"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with MLflow 3 for models - How is MLflow 3 for models different from MLflow 2

[← What is MLflow 3 for models? + What is MLflow 3 for GenAI?](<01_What_is_MLflow_3_for_models_What_i.md>) · [Migrating from MLflow 2.x →](<03_Migrating_from_MLflow_2_x.md>) · section 2/3 of [Get started with MLflow 3 for models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - This article describes how to install MLflow 3 and includes several demo notebooks to get started.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow-3-install](https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow-3-install); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow 3 for models on Azure Databricks enables you to:

- Centrally track and analyze the performance of your models across all environments, from interactive queries in a development notebook through production batch or real-time serving deployments.



- View and access model metrics and parameters from the model version page in Unity Catalog and from the REST API, across all workspaces and experiments.

![Model version page in Unity Catalog showing metrics from multiple runs.](<../../_media/uc_model_version_page_5ab7db_13b9db.png>)

- Orchestrate evaluation and deployment workflows using Unity Catalog and access comprehensive status logs for each version of your model.



These capabilities simplify and streamline machine learning model development, evaluation, and production deployment.

### Logged Models

Much of the new functionality of MLflow 3 derives from the new concept of a `LoggedModel`. For deep learning and traditional machine learning models, `LoggedModels` elevates the concept of a model produced by a training run, establishing it as a dedicated object to track the model lifecycle across different training and evaluation runs.

`LoggedModels` capture metrics, parameters, and traces across phases of development (training and evaluation) and across environments (development, staging, and production). When a `LoggedModel` is promoted to Unity Catalog as a Model Version, all performance data from the original `LoggedModel` becomes visible on the UC Model Version page, providing visibility across all workspaces and experiments. For more details, see [Track and compare models using MLflow Logged Models](<../logged_model/_index.md>).

### Deployment jobs

MLflow 3 also introduces the concept of a deployment job. Deployment jobs use Lakeflow Jobs to manage the model lifecycle, including steps like evaluation, approval, and deployment. These model workflows are governed by Unity Catalog, and all events are saved to an activity log that is available on the model version page in Unity Catalog.
