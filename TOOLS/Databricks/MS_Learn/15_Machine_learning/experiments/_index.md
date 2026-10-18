---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/experiments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Organize training runs with MLflow experiments

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and manage MLflow experiments to organize agent traces, LLM application evaluations, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments](https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Experiments are units of organization for your MLflow runs, including agent traces, LLM application evaluations, and [model training runs](<../runs/_index.md>). There are two types of experiments: workspace and notebook.

- You can create a workspace experiment from the Azure Databricks UI or the MLflow API. Workspace experiments are not associated with any notebook, and any notebook can log a run to these experiments by using the experiment ID or the experiment name.
- A notebook experiment is associated with a specific notebook. Azure Databricks automatically creates a notebook experiment if there is no active experiment when you start a run using [mlflow.start\_run()](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.start_run).

To see all of the experiments in a workspace that you have access to, in the sidebar, under **AI/ML**, click **Experiments**.

![Experiments page](<../../_media/experiments_page_30bbf7_cf81a9.png>)

## Sections (read in order)

1. [Create workspace experiment](<01_Create_workspace_experiment.md>)
2. [Create notebook experiment](<02_Create_notebook_experiment.md>)
3. [View experiments](<03_View_experiments.md>)
4. [Manage experiments](<04_Manage_experiments.md>)
