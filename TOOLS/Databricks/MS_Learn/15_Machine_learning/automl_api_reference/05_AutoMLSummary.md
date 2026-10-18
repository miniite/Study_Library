---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_api_reference/05_AutoMLSummary"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML Python API reference - `AutoMLSummary`

[← Import notebook](<04_Import_notebook.md>) · [`TrialInfo` →](<06_TrialInfo.md>) · section 5/6 of [AutoML Python API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to create AutoML runs using the AutoML API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Summary object for an AutoML run that describes the metrics, parameters, and other details for each of the trials. You also use this object to load the model trained by a specific trial.

| Property | Type | Description |
| --- | --- | --- |
| `experiment` | `mlflow.entities.Experiment` | The MLflow experiment used to log the trials. |
| `trials` | `List[TrialInfo]` | A list of [TrialInfo](#trial-info) objects containing information about all the trials that were run. |
| `best_trial` | `TrialInfo` | A [TrialInfo](#trial-info) object containing information about the trial that resulted in the best weighted score for the primary metric. |
| `metric_distribution` | `str` | The distribution of weighted scores for the primary metric across all trials. |
| `output_table_name` | `str` | Used with forecasting only and only if output\_database is provided. Name of the table in output\_database containing the model's predictions. |
