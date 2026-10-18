---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/production_monitoring/02_Configure_a_SQL_warehouse_for_Unit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up production monitoring - Configure a SQL warehouse for Unity Catalog traces

[← Prerequisites](<01_Prerequisites.md>) · [Get started →](<03_Get_started.md>) · section 2/5 of [Set up production monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Set up automated quality monitoring in MLflow by scheduling scorers to run on a sample of production GenAI traces for continuous quality assessment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your traces are stored in Unity Catalog, the monitoring job runs scorer queries against the Unity Catalog tables through a SQL warehouse. Configure a warehouse ID on the experiment before you register scorers, or monitoring jobs fail with an error indicating that the `mlflow.monitoring.sqlWarehouseId` tag is missing.

Set the SQL warehouse ID using [`set_databricks_monitoring_sql_warehouse_id()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html#mlflow.tracing.set_databricks_monitoring_sql_warehouse_id). This helper stores the ID in the `mlflow.monitoring.sqlWarehouseId` experiment tag, which is where the monitoring job reads it from:

```python
from mlflow.tracing import set_databricks_monitoring_sql_warehouse_id

# Set the SQL warehouse ID for monitoring
set_databricks_monitoring_sql_warehouse_id(
    sql_warehouse_id="<SQL_WAREHOUSE_ID>",
    experiment_id="<EXPERIMENT_ID>"  # Optional, uses active experiment if not specified
)
```

Note

Setting the `MLFLOW_TRACING_SQL_WAREHOUSE_ID` environment variable in your notebook or application is not a substitute. It applies only to the process where you set it. The monitoring job runs separately and reads the warehouse ID from the experiment tag. Use `set_databricks_monitoring_sql_warehouse_id()` so the warehouse ID persists on the experiment.

Configuring monitoring for Unity Catalog traces requires the following workspace-level permissions:

- `CAN USE` on the SQL warehouse.
- `CAN EDIT` on the MLflow experiment.
- Permission on the monitoring job (automatically granted when you register the first scorer).

The monitoring job runs under the identity of the user who first registered a scorer on the experiment. This user's permissions determine what the monitoring job can access.
