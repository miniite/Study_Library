---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/databricks_autologging/01_Requirements_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Autologging - Requirements + How it works

[← overview](<_index.md>) · [Usage →](<02_Usage.md>) · section 1/3 of [Databricks Autologging](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about Azure Databricks Autologging with MLflow, a no-code solution that extends MLflow's automatic logging solution to track your machine learning training experiments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging](https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Databricks Autologging is generally available in all regions with Databricks Runtime 10.4 LTS ML or above.
- Databricks Autologging is available in select preview regions with Databricks Runtime 9.1 LTS ML or above.

When you attach an interactive Python notebook to an Azure Databricks cluster, Databricks Autologging
calls [mlflow.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog)
to set up tracking for your model training sessions. When you train models in the notebook,
model training information is automatically tracked with
[MLflow Tracking](<../tracking/_index.md>). For information about how this model training
information is secured and managed, see [Security and data management](#security-and-data-management).

Note

Autologging is not automatically enabled on serverless compute. For serverless compute clusters, you must explicitly call [`mlflow.autolog()`](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog) to enable autologging functionality.

The default configuration for the
[mlflow.autolog()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.autolog) call is:

```python
mlflow.autolog(
    log_input_examples=False,
    log_model_signatures=True,
    log_models=True,
    disable=False,
    exclusive=False,
    disable_for_unsupported_versions=True,
    silent=False
)
```

You can [customize the autologging configuration](#customize-logging-behavior).
