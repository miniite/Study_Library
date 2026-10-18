---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/09_Search_for_a_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Search for a model

[← Annotate a model or model version](<08_Annotate_a_model_or_model_version.md>) · [Delete a model or model version →](<10_Delete_a_model_or_model_version.md>) · section 9/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can search for models in the Workspace Model Registry using the UI or the API.

Note

When you search for a model, only models for which you have at least CAN READ permissions are returned.

### Search for a model using the UI

To display registered models, click ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models** in the sidebar.

To search for a specific model, enter text in the search box. You can enter the name of a model or any part of the name:

![Registered models search](<../../_media/registered_models_a60a78_32d545.png>)

You can also search on tags. Enter tags in this format: `tags.<key>=<value>`. To search for multiple tags, use the `AND` operator.

![Tag-based search](<../../_media/search_with_tags_884175_27bd94.png>)

You can search on both the model name and tags using the [MLflow search syntax](https://www.mlflow.org/docs/latest/search-runs.html#syntax). For example:

![Name and tag-based search](<../../_media/model_search_name_and_tag_0c2142_e89a37.png>)

### Search for a model using the API

You can search for registered models in the Workspace Model Registry with the MLflow [search\_registered\_models()](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=search_registered_models#mlflow.search_registered_models) method.

If you have [set tags](#annotate-a-model-version-using-the-api) on your models, you can also search by those tags with `search_registered_models()`.

```python
import mlflow
from pprint import pprint

print(f"Find registered models with a specific tag value")
for m in mlflow.search_registered_models(f"tags.`<key-value>`='<tag-value>'"):
  pprint(dict(m), indent=4)
```

You can also search for a specific model name and list its version details using MLflow [search\_model\_versions()](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=search_model_versions#mlflow.search_model_versions) method:

```python
import mlflow
from pprint import pprint

[pprint(mv) for mv in mlflow.search_model_versions("name='<model-name>'")]
```

This outputs:

```console
{   'creation_timestamp': 1582671933246,
    'current_stage': 'Production',
    'description': 'A random forest model containing 100 decision trees '
                   'trained in scikit-learn',
    'last_updated_timestamp': 1582671960712,
    'name': 'sk-learn-random-forest-reg-model',
    'run_id': 'ae2cc01346de45f79a44a320aab1797b',
    'source': './mlruns/0/ae2cc01346de45f79a44a320aab1797b/artifacts/sklearn-model',
    'status': 'READY',
    'status_message': None,
    'user_id': None,
    'version': 1 }

{   'creation_timestamp': 1582671960628,
    'current_stage': 'None',
    'description': None,
    'last_updated_timestamp': 1582671960628,
    'name': 'sk-learn-random-forest-reg-model',
    'run_id': 'd994f18d09c64c148e62a785052e6723',
    'source': './mlruns/0/d994f18d09c64c148e62a785052e6723/artifacts/sklearn-model',
    'status': 'READY',
    'status_message': None,
    'user_id': None,
    'version': 2 }
```
