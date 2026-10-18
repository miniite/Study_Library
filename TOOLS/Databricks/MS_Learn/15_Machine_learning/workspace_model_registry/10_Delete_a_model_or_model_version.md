---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/10_Delete_a_model_or_model_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Delete a model or model version

[← Search for a model](<09_Search_for_a_model.md>) · [overview ↑](<_index.md>) · section 10/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can delete a model using the UI or the API.

### Delete a model version or model using the UI

Warning

You cannot undo this action. You can transition a model version to the Archived stage rather than deleting it from the registry. When you delete a model, all model artifacts stored by the Workspace Model Registry and all the metadata associated with the registered model are deleted.

Note

You can only delete models and model versions in the None or Archived stage. If a registered model has versions in the Staging or Production stage, you must transition them to either the None or Archived stage before deleting the model.

To delete a model version:

1. Click ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models** in the sidebar.
2. Click a model name.
3. Click a model version.
4. Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) at the upper right corner of the screen and select **Delete** from the drop-down menu.

To delete a model:

1. Click ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models** in the sidebar.
2. Click a model name.
3. Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) at the upper right corner of the screen and select **Delete** from the drop-down menu.

### Delete a model version or model using the API

Warning

You cannot undo this action. You can transition a model version to the Archived stage rather than deleting it from the registry. When you delete a model, all model artifacts stored by the Workspace Model Registry and all the metadata associated with the registered model are deleted.

Note

You can only delete models and model versions in the None or Archived stage. If a registered model has versions in the Staging or Production stage, you must transition them to either the None or Archived stage before deleting the model.

#### Delete a model version

To delete a model version, use the MLflow Client API `delete_model_version()` method:

```python
# Delete versions 1,2, and 3 of the model
client = MlflowClient()
versions=[1, 2, 3]
for version in versions:
  client.delete_model_version(name="<model-name>", version=version)
```

#### Delete a model

To delete a model, use the MLflow Client API `delete_registered_model()` method:

```python
client = MlflowClient()
client.delete_registered_model(name="<model-name>")
```

## Share models across workspaces

Databricks recommends using [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>) to share models across workspaces. Unity Catalog provides out-of-the-box support for cross-workspace model access, governance, and audit logging.

However, if using the workspace model registry, you can also [share models across multiple workspaces](<../multiple_workspaces.md>) with some setup. For example, you can develop and log a model in your own workspace and then access it from another workspace using a remote Workspace model registry. This is useful when multiple teams share access to models. You can create multiple workspaces and use and manage models across these environments.

## Copy MLflow objects between workspaces

To import or export MLflow objects to or from your Azure Databricks workspace, you can use the community-driven open source project [MLflow Export-Import](https://github.com/mlflow/mlflow-export-import#why-use-mlflow-export-import) to migrate MLflow experiments, models, and runs between workspaces.

With these tools, you can:

- Share and collaborate with other data scientists in the same or another tracking server. For example, you can clone an experiment from another user into your workspace.
- Copy a model from one workspace to another, such as from a development to a production workspace.
- Copy MLflow experiments and runs from your local tracking server to your Databricks workspace.
- Back up mission critical experiments and models to another Databricks workspace.

## Example

This example illustrates how to use the Workspace Model Registry to build a machine learning application.

[Workspace Model Registry example](<../workspace_model_registry_example/_index.md>)
