---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking/01_MLflow_tracking_with_experiments_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model development using MLflow - MLflow tracking with experiments, runs, and models

[← overview](<_index.md>) · [MLflow tracking API →](<02_MLflow_tracking_API.md>) · section 1/5 of [Track model development using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about MLflow experiments and tracking for agents, LLM applications, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking](https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The model development process is iterative, and it can be challenging to keep track of your work as you develop and optimize a model. In Azure Databricks, you can use [MLflow tracking](https://mlflow.org/docs/latest/tracking.html) to help you keep track of the model development process, including parameter settings or combinations you have tried and how they affected the model's performance.

MLflow tracking uses *experiments*, *runs*, and *models* to log and track your ML and deep learning model development. A run is a single execution of model code. During an MLflow run, you can log model parameters and results. An experiment is a collection of related runs. In an experiment, you can compare and filter runs to understand how your model performs and how its performance depends on the parameter settings, input data, and so on. A model is a collection of artifacts that represent a trained machine learning model.

With [MLflow 3](<../mlflow_3_install/_index.md>), `LoggedModels` elevates the concept of a model produced by a run, establishing it as a distinct entity to track the model lifecycle across different training and evaluation runs.

- [Organize training runs with MLflow experiments](<../experiments/_index.md>)
- [Track and compare models using MLflow Logged Models](<../logged_model/_index.md>)
- [View training results with MLflow runs](<../runs/_index.md>)
- [Build dashboards with MLflow metadata in system tables](<../build_dashboards.md>)

Note

Starting March 27, 2024, MLflow imposes a quota limit on the number of total parameters, tags, and metric steps for all existing and new runs, and the number of total runs for all existing and new experiments, see [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). If you hit the runs per experiment quota, Databricks recommends you delete runs that you no longer need [using the delete runs API in Python](<../runs/_index.md>). If you hit other quota limits, Databricks recommends adjusting your logging strategy to keep under the limit. If you require an increase to this limit, reach out to your Databricks account team with a brief explanation of your use case, why the suggested mitigation approaches do not work, and the new limit you request.
