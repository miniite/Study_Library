---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log, load, and register MLflow models

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/models)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to log, load and register MLflow models for model deployment. This article also includes guidance on how to log model dependencies so they are reproduced in your deployment environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/models](https://learn.microsoft.com/en-us/azure/databricks/mlflow/models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An MLflow [Model](https://mlflow.org/docs/latest/models.html) is a standard format for packaging machine learning models that can be used in a variety of downstream tools—for example, batch inference on Apache Spark or real-time serving through a REST API. The format defines a convention that lets you save a model in different [flavors](https://www.mlflow.org/docs/latest/models.html#built-in-model-flavors) (python-function, pytorch, sklearn, and so on), that can be understood by different model [serving and inference platforms](https://www.mlflow.org/docs/latest/models.html#built-in-deployment-tools).

To learn how to log and score a streaming model, see [How to save and load a streaming model](https://mlflow.org/docs/latest/models.html#demonstrating-predict-stream).

[MLflow 3](<../mlflow_3_install/_index.md>) introduces significant enhancements to MLflow models by introducing a new, dedicated `LoggedModel` object with its own metadata such as metrics and parameters. For more details, see [Track and compare models using MLflow Logged Models](<../logged_model/_index.md>).

## Sections (read in order)

1. [Log and load models](<01_Log_and_load_models.md>)
2. [Register models in the Model Registry](<02_Register_models_in_the_Model_Regis.md>)
3. [Download model artifacts](<03_Download_model_artifacts.md>)
