---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/logged_model/02_Search_and_filter_Logged_Models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track and compare models using MLflow Logged Models - Search and filter Logged Models

[← Improved tracking for AI and deep learning models + Create a Logged Model](<01_Improved_tracking_for_AI_and_deep.md>) · [overview ↑](<_index.md>) · section 2/2 of [Track and compare models using MLflow Logged Models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Track models using MLflow LoggedModels.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model](https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From the **Models** tab, you can search and filter Logged Models based on their attributes, parameters, tags, and metrics.

![Model tracking UI search logged models.](<../../_media/mlflow_logged_models_search_8b153d_870d3c.png>)

You can filter metrics based on dataset-specific performance, and only models with matching metric values on the given datasets are returned. If dataset filters are provided without any metric filters, models with *any* metrics on those datasets are returned.

You can filter based on the following attributes:

- `model_id`
- `model_name`
- `status`
- `artifact_uri`
- `creation_time` (numeric)
- `last_updated_time` (numeric)

Use the following operators to search and filter string-like attributes, parameters, and tags:

- `=`, `!=`, `IN`, `NOT IN`

Use the following comparison operators to search and filter numeric attributes and metrics,:

- `=`, `!=`, `>`, `<`, `>=`, `<=`

### Search Logged Models programmatically

You can search for Logged Models using the MLflow API:

```python
## Get a Logged Model using a model_id
mlflow.get_logged_model(model_id = <my-model-id>)

## Get all Logged Models that you have access to
mlflow.search_logged_models()

## Get all Logged Models with a specific name
mlflow.search_logged_models(
  filter_string = "model_name = <my-model-name>"
)

## Get all Logged Models created within a certain time range
mlflow.search_logged_models(
  filter_string = "creation_time >= <creation_time_start> AND creation_time <= <creation_time_end>"
)

## Get all Logged Models with a specific param value
mlflow.search_logged_models(
  filter_string = "params.<param_name> = <param_value_1>"
)

## Get all Logged Models with specific tag values
mlflow.search_logged_models(
  filter_string = "tags.<tag_name> IN (<tag_value_1>, <tag_value_2>)"
)

## Get all Logged Models greater than a specific metric value on a dataset, then order by that metric value
mlflow.search_logged_models(
  filter_string = "metrics.<metric_name> >= <metric_value>",
  datasets = [
    {"dataset_name": <dataset_name>, "dataset_digest": <dataset_digest>}
  ],
  order_by = [
    {"field_name": metrics.<metric_name>, "dataset_name": <dataset_name>,"dataset_digest": <dataset_digest>}
  ]
)
```

For more information and additional search parameters see the [MLflow 3 API documentation](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html).

### Search runs by model inputs and outputs

You can search runs by model ID to return all runs that have the Logged Model as an input or output. For more information on the filter string syntax, see [filtering for runs](<../runs/02_Filter_runs.md#filter-runs>).

![Model tracking UI search logged models by model ID.](<../../_media/mlflow_runs_search_model_id_e7a091_52651a.png>)

You can search for runs using the MLflow API:

```python
## Get all Runs with a particular model as an input or output by model id
mlflow.search_runs(filter_string = "models.model_id = <my-model-id>")
```

## Additional resources

To learn more about other new features of MLflow 3, see the following articles:

- [Model Registry improvements with MLflow 3](<../model_registry_3.md>).
- [MLflow 3 deployment jobs](<../deployment_job/_index.md>).
