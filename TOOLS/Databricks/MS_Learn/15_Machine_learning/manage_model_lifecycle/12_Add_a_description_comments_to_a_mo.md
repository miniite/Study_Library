---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/12_Add_a_description_comments_to_a_mo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Add a description (comments) to a model or model version

[← Use tags on models](<11_Use_tags_on_models.md>) · [Promote a model across environments →](<13_Promote_a_model_across_environment.md>) · section 12/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Permissions required**: Owner of the registered model, plus `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model.

You can include a text description for any model or model version in Unity Catalog. For example, you can provide an overview of the problem or information about the methodology and algorithm used.

For models, you also have the option of using AI-generated comments. See [Add AI-generated comments to Unity Catalog objects](<../../06_Data_guides/ai_comments.md>).

### Add a description to a model using the UI

To add a description for a model, you can use AI-generated comments, or you can enter your own comments. You can edit AI-generated comments as necessary.

- To add automatically generated comments, click the **AI generate** button.
- To add your own comments, click **Add**. Enter your comments in the dialog, and click **Save**.

![uc model description buttons](<../../_media/uc_model_description_05076c_6607f6.png>)

### Add a description to a model version using the UI

To add a description to a model version in Unity Catalog, follow these steps:

1. On the model version page, click the pencil icon under **Description**.

   ![pencil icon to add comments to a model version](<../../_media/uc_model_version_description_f1e36a_3b7e07.png>)
2. Enter your comments in the dialog, and click **Save**.

### Add a description to a model or model version using the API

To update a registered model description, use the MLflow Client API `update_registered_model()` method:

```python
client = MlflowClient()
client.update_registered_model(
  name="<model-name>",
  description="<description>"
)
```

To update a model version description, use the MLflow Client API `update_model_version()` method:

```python
client = MlflowClient()
client.update_model_version(
  name="<model-name>",
  version=<model-version>,
  description="<description>"
)
```

## List and search models

To get a list of registered models in Unity Catalog, use MLflow's [search\_registered\_models()](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=search_registered_models#mlflow.search_registered_models) Python API:

```python
mlflow.search_registered_models()
```

To search for a specific model name and get information about that model's versions, use `search_model_versions()`:

```python
from pprint import pprint

[pprint(mv) for mv in mlflow.search_model_versions("name='<model-name>'")]
```

Note

Not all search API fields and operators are supported for models in Unity Catalog. See [Limitations](#limitations) for details.

## Download model files (advanced use case)

In most cases, to load models, you should use MLflow APIs like `mlflow.pyfunc.load_model` or `mlflow.<flavor>.load_model` (for example, `mlflow.transformers.load_model` for HuggingFace models).

In some cases you may need to download model files to debug model behavior or model loading issues. You can download model files using `mlflow.artifacts.download_artifacts`, as follows:

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")
model_uri = f"models:/{model_name}/{version}" # reference model by version or alias
destination_path = "/local_disk0/model"
mlflow.artifacts.download_artifacts(artifact_uri=model_uri, dst_path=destination_path)
```
