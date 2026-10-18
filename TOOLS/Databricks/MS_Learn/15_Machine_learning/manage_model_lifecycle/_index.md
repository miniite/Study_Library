---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog

**Learn page, split into 14 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

- This page documents Models in Unity Catalog, which Databricks recommends for governing and deploying models. If your workspace is not enabled for Unity Catalog, the functionality on this page is not available. Instead, see [Manage model lifecycle using the Workspace Model Registry (legacy)](<../workspace_model_registry/_index.md>). For guidance on how to upgrade from the Workspace Model Registry to Unity Catalog, see [Migrate workflows and models to Unity Catalog](<../migrate_to_uc/_index.md>).
- Models in Unity Catalog isn't available in Azure Government regions.

This article describes how to use Models in Unity Catalog as part of your machine learning workflow to manage the full lifecycle of ML models. Databricks provides a hosted version of MLflow Model Registry in [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>). Models in Unity Catalog extends the benefits of Unity Catalog to ML models, including centralized access control, auditing, lineage, and model discovery across workspaces. Models in Unity Catalog is compatible with the open-source MLflow Python client.

For an overview of Model Registry concepts, see [MLflow on Databricks](<../mlflow/_index.md>).

[MLflow 3](<../mlflow_3_install/_index.md>) makes significant enhancements to the MLflow Model Registry in Unity Catalog, allowing your models to directly capture data like parameters and metrics and make them available across all workspaces and experiments. The default registry URI in MLflow 3 is `databricks-uc`, meaning the MLflow Model Registry in Unity Catalog will be used. For more details, see [Get started with MLflow 3 for models](<../mlflow_3_install/_index.md>) and [Model Registry improvements with MLflow 3](<../model_registry_3.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Install and configure MLflow client for Unity Catalog](<02_Install_and_configure_MLflow_clien.md>)
3. [Train and register Unity Catalog-compatible models](<03_Train_and_register_Unity_Catalog_c.md>)
4. [Use model aliases](<04_Use_model_aliases.md>)
5. [Share models across workspaces](<05_Share_models_across_workspaces.md>)
6. [Track the data lineage of a model in Unity Catalog](<06_Track_the_data_lineage_of_a_model.md>)
7. [Control access to models](<07_Control_access_to_models.md>)
8. [View and manage models in the UI](<08_View_and_manage_models_in_the_UI.md>)
9. [Copy a model version](<09_Copy_a_model_version.md>)
10. [Delete a model or model version](<10_Delete_a_model_or_model_version.md>)
11. [Use tags on models](<11_Use_tags_on_models.md>)
12. [Add a description (comments) to a model or model version](<12_Add_a_description_comments_to_a_mo.md>)
13. [Promote a model across environments](<13_Promote_a_model_across_environment.md>)
14. [Limitations](<14_Limitations.md>)
