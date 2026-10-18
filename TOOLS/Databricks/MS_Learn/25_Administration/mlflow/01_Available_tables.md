---
id: "TOOLS/Databricks/MS_Learn/25_Administration/mlflow/01_Available_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow system tables reference - Available tables

[← overview](<_index.md>) · [Table schemas →](<02_Table_schemas.md>) · section 1/4 of [MLflow system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn to use the MLflow system tables to query experiment run metadata in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `mlflow` schema includes the following tables:

- `system.mlflow.experiments_latest`: Records experiment names and soft-deletion events. This data is similar to the [experiments page](<../../15_Machine_learning/experiments/_index.md>) in the MLflow UI.
- `system.mlflow.runs_latest`: Records run-lifecycle information, the params and tags associated with each run, and aggregated stats of min, max, and latest values of all metrics. This data is similar to the [runs search or runs detail page](<../../15_Machine_learning/runs/_index.md>).
- `system.mlflow.run_metrics_history`: Records the name, value, timestamp, and step of all metrics logged on runs, which can be used to plot detailed timeseries from runs. This data is similar to the metrics tab on the [runs detail page](<../../15_Machine_learning/runs/_index.md>).

The following is an example of plotting run information using a dashboard:

![run details dashboard](<../../_media/dashboard_run_details_c8b358_850b78.png>)
