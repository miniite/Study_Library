---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/logged_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track and compare models using MLflow Logged Models

**Learn page, split into 2 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model)

<!-- explainer:start -->
> **From Microsoft Learn** - Track models using MLflow LoggedModels.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model](https://learn.microsoft.com/en-us/azure/databricks/mlflow/logged-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow Logged Models help you track a model's progress throughout its lifecycle. When you train a model, use `mlflow.<model-flavor>.log_model()` to create a `LoggedModel` that ties together all of its critical information using a unique ID. To leverage the power of `LoggedModels`, get started with [MLflow 3](<../mlflow_3_install/_index.md>).

For AI applications, `LoggedModels` can be created to capture git commits or sets of parameters as dedicated objects that can then be linked to traces and metrics. In deep learning and classical ML, `LoggedModels` are produced from MLflow runs, which are existing concepts in MLflow and can be thought of as jobs that execute model code. Training runs produce models as outputs, and evaluation runs use existing models as input to produce metrics and other information you can use to assess the performance of a model.

The `LoggedModel` object persists throughout the model's lifecycle, across different environments, and contains links to artifacts such as metadata, metrics, parameters, and the code used to generate the model. Logged Model tracking lets you compare models against each other, find the most performant model, and track down information during debugging.

Logged Models can also be registered to the Unity Catalog model registry, making information about the model from all MLflow experiments and workspaces available in a single location. For more details, see [Model Registry improvements with MLflow 3](<../model_registry_3.md>).

![Model tracking flow for AI, deep learning, and traditional ML.](<../../_media/mlflow_logged_model_tracking_3362e8_6f235a.png>)

## Sections (read in order)

1. [Improved tracking for AI and deep learning models + Create a Logged Model](<01_Improved_tracking_for_AI_and_deep.md>)
2. [Search and filter Logged Models](<02_Search_and_filter_Logged_Models.md>)
