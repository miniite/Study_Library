---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/08_Annotate_a_model_or_model_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Annotate a model or model version

[← Control notification preferences](<07_Control_notification_preferences.md>) · [Search for a model →](<09_Search_for_a_model.md>) · section 8/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can provide information about a model or model version by annotating it. For example, you may want to include an overview of the problem or information about the methodology and algorithm used.

### Annotate a model or model version using the UI

The Azure Databricks UI provides several ways to annotate models and model versions. You can add text information using a description or comments, and you can add [searchable key-value tags](#search-for-a-model). Descriptions and tags are available for models and model versions; comments are only available for model versions.

- Descriptions are intended to provide information about the model.
- Comments provide a way to maintain an ongoing discussion about activities on a model version.
- Tags let you customize model metadata to make it easier to find specific models.

#### Add or update the description for a model or model version

1. From the [registered model](#registered-model-page) or [model version](#model-version-page) page, click **Edit** next to **Description**. An edit window appears.
2. Enter or edit the description in the edit window.
3. Click **Save** to save your changes or **Cancel** to close the window.

   If you entered a description of a model version, the description appears in the **Description** column in the table on the [registered model page](#registered-model-page). The column displays a maximum of 32 characters or one line of text, whichever is shorter.

#### Add comments for a model version

1. Scroll down the [model version](#model-version-page) page and click the down arrow next to **Activities**.
2. Type your comment in the edit window and click **Add Comment**.

#### Add tags for a model or model version

1. From the [registered model](#registered-model-page) or [model version](#model-version-page) page, click ![Tag icon](<../../_media/tags_ad9deb_cd62a4.png>) if it is not already open. The tags table appears.

   ![tag table](<../../_media/tags_open_f35860_627427.png>)
2. Click in the **Name** and **Value** fields and type the key and value for your tag.
3. Click **Add**.

   ![add tag](<../../_media/tag_add_ad6d03_e7086d.png>)

#### Edit or delete tags for a model or model version

To edit or delete an existing tag, use the icons in the **Actions** column.

![tag actions](<../../_media/tag_edit_or_delete_3720b1_28d5b1.png>)

### Annotate a model version using the API

To update a model version description, use the MLflow Client API `update_model_version()` method:

```python
client = MlflowClient()
client.update_model_version(
  name="<model-name>",
  version=<model-version>,
  description="<description>"
)
```

To set or update a tag for a registered model or model version, use the MLflow Client API [`set_registered_model_tag()`](https://www.mlflow.org/docs/latest/python_api/mlflow.tracking.html#mlflow.tracking.MlflowClient.set_registered_model_tag)) or [`set_model_version_tag()`](https://www.mlflow.org/docs/latest/python_api/mlflow.tracking.html#mlflow.tracking.MlflowClient.set_model_version_tag) method:

```python
client = MlflowClient()
client.set_registered_model_tag()(
  name="<model-name>",
  key="<key-value>",
  tag="<tag-value>"
)
```

```python
client = MlflowClient()
client.set_model_version_tag()(
  name="<model-name>",
  version=<model-version>,
  key="<key-value>",
  tag="<tag-value>"
)
```

## Rename a model (API only)

To rename a registered model, use the MLflow Client API `rename_registered_model()` method:

```python
client=MlflowClient()
client.rename_registered_model("<model-name>", "<new-model-name>")
```

Note

You can rename a registered model only if it has no versions, or all versions are in the None or Archived stage.
