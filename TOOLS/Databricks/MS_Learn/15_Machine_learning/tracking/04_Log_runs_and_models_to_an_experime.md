---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking/04_Log_runs_and_models_to_an_experime"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model development using MLflow - Log runs and models to an experiment

[← Where MLflow runs are logged](<03_Where_MLflow_runs_are_logged.md>) · [Why model training metrics and outputs may vary →](<05_Why_model_training_metrics_and_out.md>) · section 4/5 of [Track model development using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about MLflow experiments and tracking for agents, LLM applications, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking](https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow can automatically log training code written in many machine learning and deep learning frameworks. This is the easiest way to get started using MLflow tracking. See the [example notebook](#autologging).

For more control over which parameters and metrics are logged, or to log additional artifacts such as CSV files or plots, use the MLflow logging API. See the [example notebook](#logging-api).

### Use autologging to track model development

This example notebook shows how to use autologging with [scikit-learn](https://scikit-learn.org/stable/index.html). For information about autologging with other Python libraries, see [the MLflow autologging documentation](https://mlflow.org/docs/latest/tracking/autolog.html?highlight=autolog#supported-libraries).

#### MLflow 3

#### MLflow autologging Python notebook for MLflow 3

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-quick-start-python-mlflow-3.html)

#### MLflow 2.x

#### MLflow autologging Python notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-quick-start-python.html)

### Use the logging API to track model development

This example notebook shows how to use the [Python logging API](https://mlflow.org/docs/latest/python_api/index.html). MLflow also has [REST, R, and Java APIs](https://mlflow.org/docs/latest/tracking.html).

#### MLflow 3

#### MLflow logging API Python notebook for MLflow 3

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-logging-api-quick-start-python-mlflow-3.html)

#### MLflow 2.x

#### MLflow logging API Python notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-logging-api-quick-start-python.html)

### Log runs to a workspace experiment

By default, when you train a model in a Databricks notebook, runs are logged to the notebook experiment. Only MLflow runs initiated within a notebook can be logged to the notebook experiment.

MLflow runs launched from any notebook or from the APIs can be logged to a workspace experiment. To log runs to a workspace experiment, use code similar to the following in your notebook or API call:

```python
experiment_name = "/Shared/name_of_experiment/"
mlflow.set_experiment(experiment_name)
```

For instructions on creating a workspace experiment, see [Create workspace experiment](<../experiments/_index.md>). For information about viewing logged runs, see [View notebook experiment](<../experiments/03_View_experiments.md#view-notebook-experiment>) and [View workspace experiment](<../experiments/03_View_experiments.md#view-workspace-experiment>).

## Analyze MLflow runs programmatically

You can access MLflow run data programmatically using the following two DataFrame APIs:

- The MLflow Python client [search\_runs API](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.search_runs) returns a pandas DataFrame.
- The [Read MLflow experiments](<../../06_Data_guides/mlflow_experiment.md>) data source returns an Apache Spark DataFrame.

This example demonstrates how to use the MLflow Python client to build a dashboard that visualizes changes in evaluation metrics over time, tracks the number of runs started by a specific user, and measures the total number of runs across all users:

- [Build dashboards with MLflow metadata in system tables](<../build_dashboards.md>)
