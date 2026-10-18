---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_api_reference/06_TrialInfo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML Python API reference - `TrialInfo`

[← `AutoMLSummary`](<05_AutoMLSummary.md>) · [overview ↑](<_index.md>) · section 6/6 of [AutoML Python API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create AutoML runs using the AutoML API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Summary object for each individual trial.

| Property | Type | Description |
| --- | --- | --- |
| `notebook_path` | `Optional[str]` | The path to the generated notebook for this trial in the workspace. For classification and regression, this value is set only for the best trial, while all other trials have the value set to `None`. For forecasting, this value is present for all trials. |
| `notebook_url` | `Optional[str]` | The URL of the generated notebook for this trial. For classification and regression, this value is set only for the best trial, while all other trials have the value set to `None`. For forecasting, this value is present for all trials. |
| `artifact_uri` | `Optional[str]` | The MLflow artifact URI for the generated notebook. |
| `mlflow_run_id` | `str` | The MLflow run ID associated with this trial run. |
| `metrics` | `Dict[str, float]` | The metrics logged in MLflow for this trial. |
| `params` | `Dict[str, str]` | The parameters logged in MLflow that were used for this trial. |
| `model_path` | `str` | The MLflow artifact URL of the model trained in this trial. |
| `model_description` | `str` | Short description of the model and the hyperparameters used for training this model. |
| `duration` | `str` | Training duration in minutes. |
| `preprocessors` | `str` | Description of the preprocessors run before training the model. |
| `evaluation_metric_score` | `float` | Score of primary metric, evaluated for the validation dataset. |

`TrialInfo` has a method to load the model generated for the trial.

| Method | Description |
| --- | --- |
| `load_model()` | Load the model generated in this trial, logged as an MLflow artifact. |

## `ImportNotebookResult`

| Property | Type | Description |
| --- | --- | --- |
| `path` | `str` | The path in the Databricks workspace where the notebook should be imported. This must be an absolute path. The directory will be created if it does not exist. |
| `url` | `str` | The URI of the MLflow artifact that contains the trial notebook. |
