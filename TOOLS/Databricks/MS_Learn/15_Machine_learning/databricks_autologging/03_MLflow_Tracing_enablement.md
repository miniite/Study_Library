---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/databricks_autologging/03_MLflow_Tracing_enablement"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Autologging - MLflow Tracing enablement

[← Usage](<02_Usage.md>) · [overview ↑](<_index.md>) · section 3/3 of [Databricks Autologging](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about Azure Databricks Autologging with MLflow, a no-code solution that extends MLflow's automatic logging solution to track your machine learning training experiments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging](https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow Tracing utilizes the `autolog` feature within respective model framework integrations to control
the enabling or disabling of tracing support for integrations that support tracing.

For example, to enable tracing when using a LlamaIndex model, utilize
[mlflow.llama\_index.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.llama_index.html#mlflow.llama_index.autolog)
with `log_traces=True`:

```python
import mlflow
mlflow.llama_index.autolog(log_traces=True)
```

Note

For serverless compute clusters, autologging for tracing is not automatically enabled. You must explicitly enable autologging for the specific framework integrations you want to trace (for example, `mlflow.openai.autolog()` or `mlflow.langchain.autolog()`).

The supported integrations that have trace enablement within their autolog implementations are:

- [OpenAI](https://mlflow.org/docs/latest/python_api/openai/index.html#mlflow.openai.autolog)
- [LangChain](https://mlflow.org/docs/latest/python_api/mlflow.langchain.html#mlflow.langchain.autolog)
- [LangGraph](https://mlflow.org/docs/latest/python_api/mlflow.langchain.html#mlflow.langchain.autolog)
- [LlamaIndex](https://mlflow.org/docs/latest/python_api/mlflow.llama_index.html#mlflow.llama_index.autolog)
- [AutoGen](https://mlflow.org/docs/latest/python_api/mlflow.autogen.html#mlflow.autogen.autolog)

## Security and data management

All model training information tracked with Databricks Autologging is stored in MLflow Tracking and
is secured by [MLflow Experiment permissions](<../../26_Security_compliance/access_control/_index.md>).
You can share, modify, or delete model training information using the [MLflow Tracking](<../tracking/_index.md>)
API or UI.

## Administration

Administrators can enable or disable Databricks Autologging for all interactive notebook sessions
across their workspace in the **Advanced** tab of the [admin settings page](<../../25_Administration/admin_concepts/_index.md>).
Changes do not take effect until the cluster is restarted.

## Limitations

- Databricks Autologging is enabled only on the driver node of your Azure Databricks cluster. To use
  autologging from worker nodes, you must explicitly call
  [mlflow.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog) from
  within the code executing on each worker.
- The XGBoost scikit-learn integration is not supported.

## Apache Spark MLlib, Hyperopt, and automated MLflow tracking

Databricks Autologging does not change the behavior of existing automated MLflow tracking
integrations for [Apache Spark MLlib](https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/mllib-mlflow-integration)
and [Hyperopt](<../hyperopt_spark_mlflow_integration.md>).

Note

In Databricks Runtime 10.1 ML, disabling the automated MLflow tracking integration for Apache Spark MLlib `CrossValidator` and `TrainValidationSplit` models also disables the Databricks Autologging feature for all Apache Spark MLlib models.
