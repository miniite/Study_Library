---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy)

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This documentation covers the Workspace Model Registry. If your workspace is enabled for Unity Catalog, do not use the procedures on this page. Instead, see [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>).

For guidance on how to upgrade from the Workspace Model Registry to Unity Catalog, see [Migrate workflows and models to Unity Catalog](<../migrate_to_uc/_index.md>).

If your workspace's [default catalog](<../../06_Data_guides/default.md>) is in Unity Catalog (rather than `hive_metastore`), and you are either running a cluster using Databricks Runtime 13.3 LTS or above or using [MLflow 3](<../mlflow_3_install/_index.md>), models are automatically created in and loaded from the workspace default catalog, with no configuration required. To use the Workspace Model Registry in this case, you must explicitly target it by running `import mlflow; mlflow.set_registry_uri("databricks")` at the start of your workload. A small number of workspaces where both the default catalog was configured to a catalog in Unity Catalog prior to January 2024 and the workspace model registry was used prior to January 2024 are exempt from this behavior and continue to use the Workspace Model Registry by default.

This article describes how to use the Workspace Model Registry as part of your machine learning workflow to manage the full lifecycle of ML models. The Workspace Model Registry is a Databricks-provided, hosted version of the MLflow Model Registry.

The Workspace Model Registry continues to be supported in [MLflow 3](<../mlflow_3_install/_index.md>) as in MLflow 2.x. With MLflow 3, the default registry URI is `databricks-uc`, meaning the MLflow Model Registry in Unity Catalog will be used. To use the Workspace Model Registry, you must call `mlflow.set_registry_uri("databricks")`. For more details, see [Model registry](<../mlflow_3_install/03_Migrating_from_MLflow_2_x.md#model-registry>).

The Workspace Model Registry provides:

- Chronological model lineage (which MLflow experiment and run produced the model at a given time).
- [Model Serving](<../model_serving/_index.md>).
- Model versioning.
- Stage transitions (for example, from staging to production or archived).
- [Webhooks](<../model_registry_webhooks/_index.md>) so you can automatically trigger actions based on registry events.
- Email notifications of model events.

You can also create and view model descriptions and leave comments.

This article includes instructions for both the Workspace Model Registry UI and the Workspace Model Registry API.

For an overview of Workspace Model Registry concepts, see [MLflow on Databricks](<../mlflow/_index.md>).

## Sections (read in order)

1. [Create or register a model](<01_Create_or_register_a_model.md>)
2. [Quota limits](<02_Quota_limits.md>)
3. [View models in the UI](<03_View_models_in_the_UI.md>)
4. [Control access to models](<04_Control_access_to_models.md>)
5. [Transition a model stage](<05_Transition_a_model_stage.md>)
6. [Use model for inference](<06_Use_model_for_inference.md>)
7. [Control notification preferences](<07_Control_notification_preferences.md>)
8. [Annotate a model or model version](<08_Annotate_a_model_or_model_version.md>)
9. [Search for a model](<09_Search_for_a_model.md>)
10. [Delete a model or model version](<10_Delete_a_model_or_model_version.md>)
