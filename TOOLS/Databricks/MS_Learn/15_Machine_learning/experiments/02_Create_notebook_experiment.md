---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/experiments/02_Create_notebook_experiment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Organize training runs with MLflow experiments - Create notebook experiment

[← Create workspace experiment](<01_Create_workspace_experiment.md>) · [View experiments →](<03_View_experiments.md>) · section 2/4 of [Organize training runs with MLflow experiments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create and manage MLflow experiments to organize agent traces, LLM application evaluations, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments](https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use the [mlflow.start\_run() command](https://mlflow.org/docs/latest/python_api/mlflow.html#mlflow.start_run) in a notebook, the run logs metrics and parameters to the active experiment. If no experiment is active, Azure Databricks creates a notebook experiment. A notebook experiment shares the same name and ID as its corresponding notebook. The notebook ID is the numerical identifier at the end of a [Notebook URL and ID](<../../05_Workspace_UI/workspace_details.md#workspace-notebook-url>).

Note

Users running MLflow on compute with [dedicated group access](<../../18_Compute/group_access.md>) must verify the group has permission to write to the directory where the notebook lives, or use `mlflow.set_tracking_uri("<path>")` to specify a folder for MLflow to write to.

Alternatively, you can pass an Azure Databricks workspace path to an existing notebook in [mlflow.set\_experiment()](https://www.mlflow.org/docs/latest/python_api/mlflow.html?highlight=set_experiment#mlflow.set_experiment) to create a notebook experiment for it.

For instructions on logging runs to notebook experiments, see [Log runs and models to an experiment](<../tracking/_index.md>).

Note

If you delete a notebook experiment using the API (for example, `MlflowClient.tracking.delete_experiment()` in Python), the notebook itself is moved into the Trash folder.
