---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/05_Share_models_across_workspaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Share models across workspaces

[← Use model aliases](<04_Use_model_aliases.md>) · [Track the data lineage of a model in Unity Catalog →](<06_Track_the_data_lineage_of_a_model.md>) · section 5/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Share models with users in the same region

As long as you have the appropriate privileges, you can access models in Unity Catalog from any workspace that is attached to the metastore containing the model. For example, you can access models from the `prod` catalog in a dev workspace, to facilitate comparing newly-developed models to the production baseline.

To collaborate with other users (share write privileges) on a registered model you created, you must grant ownership of the model to a group containing yourself and the users you'd like to collaborate with. Collaborators must also have the `USE CATALOG` and `USE SCHEMA` privileges on the catalog and schema containing the model. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>) for details.

### Share models with users in another region or account

To share models with users in other regions or accounts, use the OpenSharing [Databricks-to-Databricks sharing flow](<../../10_Data_sharing/opensharing/_index.md>). See [Add models to a share](<../../10_Data_sharing/create_share/_index.md>) (for providers) and [Get access in the Databricks-to-Databricks model](<../../10_Data_sharing/recipient/_index.md>) (for recipients). As a recipient, after you create a catalog from a share, you access models in that shared catalog the same way as any other model in Unity Catalog.
