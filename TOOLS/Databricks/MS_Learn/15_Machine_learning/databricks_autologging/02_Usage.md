---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/databricks_autologging/02_Usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Autologging - Usage

[← Requirements + How it works](<01_Requirements_How_it_works.md>) · [MLflow Tracing enablement →](<03_MLflow_Tracing_enablement.md>) · section 2/3 of [Databricks Autologging](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about Azure Databricks Autologging with MLflow, a no-code solution that extends MLflow's automatic logging solution to track your machine learning training experiments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging](https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Databricks Autologging, train a machine learning model in a
[supported framework](#supported-environments-and-frameworks) using an
interactive Azure Databricks Python notebook. Databricks Autologging automatically records model lineage
information, parameters, and metrics to [MLflow Tracking](<../tracking/_index.md>). You
can also [customize the behavior of Databricks Autologging](#customize-logging-behavior).

Note

Databricks Autologging is not applied to runs created using the
[MLflow fluent API](https://www.mlflow.org/docs/latest/python_api/mlflow.html) with
`mlflow.start_run()`. In these cases, you must call `mlflow.autolog()` to save autologged content
to the MLflow run. See [Track additional content](#track-additional-content).

### Customize logging behavior

To customize logging, use [mlflow.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog).
This function provides configuration parameters to enable model logging (`log_models`), log datasets (`log_datasets`),
collect input examples (`log_input_examples`), log model signatures (`log_model_signatures`), configure warnings (`silent`), and more.

### Track additional content

To track additional metrics, parameters, files, and metadata with MLflow runs created by
Databricks Autologging, follow these steps in an Azure Databricks interactive Python notebook:

1. Call [mlflow.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog)
   with `exclusive=False`.
2. Start an MLflow run using [mlflow.start\_run()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.start_run).
   You can wrap this call in `with mlflow.start_run()`; when you do this, the run is ended automatically after it completes.
3. Use [MLflow Tracking methods](https://mlflow.org/docs/latest/python_api/mlflow.html), such as
   [mlflow.log\_param()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.log_param),
   to track pre-training content.
4. Train one or more machine learning models in a framework supported by Databricks Autologging.
5. Use [MLflow Tracking methods](https://mlflow.org/docs/latest/python_api/mlflow.html), such as
   [mlflow.log\_metric()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.log_metric),
   to track post-training content.
6. If you did not use `with mlflow.start_run()` in Step 2, end the MLflow run using
   [mlflow.end\_run()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.end_run).

For example:

```python
import mlflow
mlflow.autolog(exclusive=False)

with mlflow.start_run():
  mlflow.log_param("example_param", "example_value")
  # <your model training code here>
  mlflow.log_metric("example_metric", 5)
```

### Disable Databricks Autologging

To disable Databricks Autologging in an Azure Databricks interactive Python notebook, call
[mlflow.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog) with
`disable=True`:

```python
import mlflow
mlflow.autolog(disable=True)
```

Administrators can also disable Databricks Autologging for all clusters in a workspace from
the **Advanced** tab of the [admin settings page](<../../25_Administration/admin_concepts/_index.md>). Clusters
must be restarted for this change to take effect.

## Supported environments and frameworks

Databricks Autologging is supported in interactive Python notebooks and is available for the
following ML frameworks:

- scikit-learn
- Apache Spark MLlib
- TensorFlow
- Keras
- PyTorch Lightning
- XGBoost
- LightGBM
- Gluon
- Fast.ai
- statsmodels
- PaddlePaddle
- [OpenAI](https://mlflow.org/docs/latest/llms/openai/autologging.html)
- [LangChain](https://mlflow.org/docs/latest/llms/langchain/autologging.html)

For more information about each of the supported frameworks,
see [MLflow automatic logging](https://mlflow.org/docs/latest/tracking/autolog.html).
