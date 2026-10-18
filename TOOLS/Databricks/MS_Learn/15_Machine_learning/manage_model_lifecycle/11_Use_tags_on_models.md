---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/11_Use_tags_on_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Use tags on models

[← Delete a model or model version](<10_Delete_a_model_or_model_version.md>) · [Add a description (comments) to a model or model version →](<12_Add_a_description_comments_to_a_mo.md>) · section 11/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Tags](<../../06_Data_guides/tags/_index.md>) are key-value pairs that you associate with registered models and model versions, allowing you to label and categorize them by function or status. For example, you could apply a tag with key `"task"` and value `"question-answering"` (displayed in the UI as `task:question-answering`) to registered models intended for question answering tasks. At the model version level, you could tag versions undergoing pre-deployment validation with `validation_status:pending` and those cleared for deployment with `validation_status:approved`.

**Permissions required**: Owner of or have `APPLY TAG` privilege on the registered model, plus `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model.

See [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>) to learn how to set and delete tags using the UI.

To set and delete tags using the MLflow Client API, see the examples below:

```python
from mlflow import MlflowClient
client = MlflowClient()

# Set registered model tag
client.set_registered_model_tag("prod.ml_team.iris_model", "task", "classification")

# Delete registered model tag
client.delete_registered_model_tag("prod.ml_team.iris_model", "task")

# Set model version tag
client.set_model_version_tag("prod.ml_team.iris_model", "1", "validation_status", "approved")

# Delete model version tag
client.delete_model_version_tag("prod.ml_team.iris_model", "1", "validation_status")
```

Both registered model and model version tags must meet the [platform-wide constraints](<../../06_Data_guides/tags/_index.md>).

For more details on tag client APIs, see the [MLflow API documentation](https://mlflow.org/docs/latest/python_api/mlflow.client.html).
