---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/07_Control_access_to_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Control access to models

[← Track the data lineage of a model in Unity Catalog](<06_Track_the_data_lineage_of_a_model.md>) · [View and manage models in the UI →](<08_View_and_manage_models_in_the_UI.md>) · section 7/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, registered models are a subtype of the `FUNCTION` securable object. To grant access to a model registered in Unity Catalog, you use `GRANT ON FUNCTION`. You can also use Catalog Explorer to set model ownership and permissions. For details, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>) and [Unity Catalog securable objects reference](<../../27_Unity_Catalog/securable_objects/_index.md>).

You can configure model permissions programmatically using the [Grants REST API](https://docs.databricks.com/api/workspace/grants). When you configure model permissions, set `securable_type` to `"FUNCTION"` in REST API requests. For example, use `PATCH /api/2.1/unity-catalog/permissions/function/{full_name}` to update registered model permissions.
