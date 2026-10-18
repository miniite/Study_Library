---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry example

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Workspace MLflow Model Registry to build a machine learning application that forecasts the daily power output of a wind farm.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example](https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This documentation covers the Workspace Model Registry. Azure Databricks recommends using [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>). Models in Unity Catalog provides centralized model governance, cross-workspace access, lineage, and deployment. Workspace Model Registry will be deprecated in the future.

This example illustrates how to use the Workspace Model Registry to build a machine learning application that forecasts the daily power output of a wind farm. The example shows how to:

- Track and log models with MLflow
- Register models with the Model Registry
- Describe models and make model version stage transitions
- Integrate registered models with production applications
- Search and discover models in the Model Registry
- Archive and delete models

The article describes how to perform these steps using the MLflow Tracking and MLflow Model Registry UIs and APIs.

For a notebook that performs all these steps using the MLflow Tracking and Registry APIs, see the [Model Registry example notebook](#notebook).

## Sections (read in order)

1. [Load dataset, train model, and track with MLflow Tracking](<01_Load_dataset_train_model_and_track.md>)
2. [Register and manage the model using the MLflow UI](<02_Register_and_manage_the_model_usin.md>)
3. [Register and manage the model using the MLflow API](<03_Register_and_manage_the_model_usin.md>)
4. [Load versions of the registered model using the API](<04_Load_versions_of_the_registered_mo.md>)
5. [Forecast power output with the production model](<05_Forecast_power_output_with_the_pro.md>)
6. [Create a new model version](<06_Create_a_new_model_version.md>)
7. [Archive and delete models](<07_Archive_and_delete_models.md>)
