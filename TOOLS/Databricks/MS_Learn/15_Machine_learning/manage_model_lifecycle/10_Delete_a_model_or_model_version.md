---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/10_Delete_a_model_or_model_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Delete a model or model version

[← Copy a model version](<09_Copy_a_model_version.md>) · [Use tags on models →](<11_Use_tags_on_models.md>) · section 10/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Permissions required**: Owner of the registered model, plus `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model.

You can delete a registered model or a model version within a registered model using the UI or the API.

Warning

You cannot undo this action. When you delete a model, all model artifacts stored by Unity Catalog and all the metadata associated with the registered model are deleted.

### Delete a model version or model using the UI

To delete a model or model version in Unity Catalog, follow these steps.

1. In Catalog Explorer, on the model page or model version page, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the upper-right corner.

   From the model page:

   ![model page kebab menu with delete](<../../_media/uc_delete_model_dialog_166488_1bc81e.png>)

   From the model version page:

   ![model version page kebab menu with delete](<../../_media/uc_delete_model_version_dialog_463b09_3fab77.png>)
2. Select **Delete**.
3. A confirmation dialog appears. Click **Delete** to confirm.

### Delete a model version or model using the API

To delete a model version, use the MLflow Client API `delete_model_version()` method:

```python
# Delete versions 1,2, and 3 of the model
client = MlflowClient()
versions=[1, 2, 3]
for version in versions:
  client.delete_model_version(name="<model-name>", version=version)
```

To delete a model, use the MLflow Client API `delete_registered_model()` method:

```python
client = MlflowClient()
client.delete_registered_model(name="<model-name>")
```
