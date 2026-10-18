---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking/02_MLflow_tracking_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model development using MLflow - MLflow tracking API

[← MLflow tracking with experiments, runs, and models](<01_MLflow_tracking_with_experiments_r.md>) · [Where MLflow runs are logged →](<03_Where_MLflow_runs_are_logged.md>) · section 2/5 of [Track model development using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about MLflow experiments and tracking for agents, LLM applications, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking](https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [MLflow Tracking API](https://www.mlflow.org/docs/latest/tracking.html) logs parameters, metrics, tags, and artifacts from a model run. The Tracking API communicates with an MLflow [tracking server](https://www.mlflow.org/docs/latest/tracking.html#tracking-server). When you use Databricks, a Databricks-hosted tracking server logs the data. The hosted MLflow tracking server has Python, Java, and R APIs.

MLflow is pre-installed on Databricks Runtime ML clusters. To use MLflow on a Databricks Runtime cluster, you must install the `mlflow` library. For instructions on installing a library onto a cluster, see [Install a library on a cluster](<../../18_Compute/cluster_libraries.md#install-libraries>). To use MLflow 3 and its state-of-the-art tracking capabilities, make sure to upgrade to the latest version (see [Install MLflow 3](<../mlflow_3_install/03_Migrating_from_MLflow_2_x.md#install-mlflow-3>)).
