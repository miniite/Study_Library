---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/migrate_to_uc/01_Introduction_to_models_in_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workflows and models to Unity Catalog - Introduction to models in Unity Catalog

[← overview](<_index.md>) · [Step 2. Assign Unity Catalog permissions to the model →](<02_Step_2_Assign_Unity_Catalog_permis.md>) · section 1/5 of [Migrate workflows and models to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Migrate models to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Models in Unity Catalog extends the benefits of Unity Catalog to ML models, including centralized access control, auditing, lineage, and model sharing and discovery across workspaces. Models in Unity Catalog also provides greater flexibility in managing the model lifecycle.

When you migrate models to Unity Catalog, some model lifecycle steps are done differently:

- Workspace Model Registry permissions are replaced by account-level Unity Catalog permissions. See [Step 2. Assign Unity Catalog permissions to the model](#permissions).
- Stages are replaced by custom aliases and tags. Instead of four fixed stages, you can create up to 10 custom and reassignable aliases. You can also set tags to label models. See [Step 4. Migrate model metadata](#stages-tags).
- Deployment jobs are used to transition models through their lifecycle. See [Step 6. (Optional) Create a deployment job](#deployment-job).

## Step 1. Create a model in Unity Catalog

See [Train and register Unity Catalog-compatible models](<../manage_model_lifecycle/_index.md>).
