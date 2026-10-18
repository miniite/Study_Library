---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View training results with MLflow runs

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs. For more information about MLflow experiments, see [Organize training runs with MLflow experiments](<../experiments/_index.md>).

An MLflow *run* corresponds to a single execution of model code. Each run records information such as the notebook that launched the run, any models created by the run, model parameters and metrics saved as key-value pairs, tags for run metadata, and any artifacts, or output files, created by the run.

All MLflow runs are logged to the [active experiment](<../tracking/03_Where_MLflow_runs_are_logged.md#where-mlflow-runs-are-logged>). If you have not explicitly set an experiment as the active experiment, runs are logged to the notebook experiment.

## Sections (read in order)

1. [View run details](<01_View_run_details.md>)
2. [Filter runs](<02_Filter_runs.md>)
3. [Download runs](<03_Download_runs.md>)
4. [Delete runs](<04_Delete_runs.md>)
5. [Restore runs](<05_Restore_runs.md>)
6. [Compare runs](<06_Compare_runs.md>)
