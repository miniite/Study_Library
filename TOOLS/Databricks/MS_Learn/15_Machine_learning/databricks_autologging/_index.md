---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/databricks_autologging"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Autologging

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Azure Databricks Autologging with MLflow, a no-code solution that extends MLflow's automatic logging solution to track your machine learning training experiments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging](https://learn.microsoft.com/en-us/azure/databricks/mlflow/databricks-autologging); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page covers how to customize [Databricks Autologging](#), which automatically captures model parameters, metrics, files, and lineage information when you train models from a variety of popular machine learning libraries. Training sessions are recorded as [MLflow tracking runs](<../tracking/_index.md>). Model files are also tracked so you can easily log them to the [MLflow Model Registry](<../manage_model_lifecycle/_index.md>).

Note

To enable trace logging for AI workloads, MLflow supports [OpenAI autologging](https://mlflow.org/docs/latest/llms/openai/autologging.html).

The following video shows Databricks Autologging with a scikit-learn model training session in an
interactive Python notebook. Tracking information is automatically captured and displayed in the
Experiment Runs sidebar and in the MLflow UI.



## Sections (read in order)

1. [Requirements + How it works](<01_Requirements_How_it_works.md>)
2. [Usage](<02_Usage.md>)
3. [MLflow Tracing enablement](<03_MLflow_Tracing_enablement.md>)
