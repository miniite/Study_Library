---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/migrate_to_uc/02_Step_2_Assign_Unity_Catalog_permis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workflows and models to Unity Catalog - Step 2. Assign Unity Catalog permissions to the model

[← Introduction to models in Unity Catalog](<01_Introduction_to_models_in_Unity_Ca.md>) · [Step 3. Copy model versions →](<03_Step_3_Copy_model_versions.md>) · section 2/5 of [Migrate workflows and models to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Migrate models to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog has a [unified permission model](<../../27_Unity_Catalog/privileges_reference/_index.md>). To learn how to assign permissions to models in Unity Catalog, see [Control access to models](<../manage_model_lifecycle/07_Control_access_to_models.md#control-access-to-models>).

The following table shows the relationship between permissions in the workspace model registry and privileges in Unity Catalog. In addition to the privileges shown in the table, all actions also require `USE CATALOG` and `USE SCHEMA` privileges.

| Workspace model registry | Unity Catalog | Notes |
| --- | --- | --- |
| **Can read** | **EXECUTE** |  |
| **Can edit** | **CREATE MODEL VERSION** + **APPLY TAG** | Users with these privileges are not able to edit the **Description** of models or model versions. |
| **Can manage staging versions** | **APPLY TAG** + deployment job | In Unity Catalog, deployment jobs are used to control the movement of model versions through lifecycle stages. For details, see [MLflow 3 deployment jobs](<../deployment_job/_index.md>). |
| **Can manage production versions** | **APPLY TAG** + deployment job | In Unity Catalog, deployment jobs are used to control the movement of model versions through lifecycle stages. For details, see [MLflow 3 deployment jobs](<../deployment_job/_index.md>). |
| **Can manage** | **MANAGE** |  |
