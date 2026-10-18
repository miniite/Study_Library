---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_monitor_api/02_Refresh_and_view_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a data profile using the API - Refresh and view results

[← Requirements + Profile types](<01_Requirements_Profile_types.md>) · [Schedule →](<03_Schedule.md>) · section 2/4 of [Create a data profile using the API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Deprecated. Learn how to use the legacy quality\_monitors API to create a data profile for a table. Learn about the types of profiles available.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To see the refresh history, you must use the Databricks workspace from which data profiling was enabled.

To refresh metrics tables, use `create_refresh`. For example:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
run_info = w.data_quality.create_refresh(
  object_type=table_object_type, object_id=table_id, refresh=Refresh(
   object_type=table_object_type,
   object_id=table_id,
 )
)
```

When you call `create_refresh` from a notebook, the metric tables are created or updated. This calculation runs on serverless compute, not on the cluster that the notebook is attached to. You can continue to run commands in the notebook while the statistics are updated.

For information about the statistics that are stored in metric tables, see [Monitor metric tables](<../monitor_output/_index.md>) Metric tables are Unity Catalog tables. You can query them in notebooks or in the SQL query explorer, and view them in Catalog Explorer.

To display the history of all refreshes associated with a profile, use `list_refreshes`.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
it = w.data_quality.list_refresh(object_type=table_object_type, object_id=table_id)
```

To get the status of a specific run that has been queued, running, or finished, use `get_refresh`.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
it = w.data_quality.list_refresh(object_type=table_object_type, object_id=table_id)

run_info = next(it, None)
while run_info.state in (RefreshState.MONITOR_REFRESH_STATE_PENDING, RefreshState.MONITOR_REFRESH_STATE_RUNNING):
  run_info = w.data_quality.get_refresh(object_type=table_object_type, object_id=table_id, refresh_id=run_info.refresh_id)
  time.sleep(30)
```

## View profile settings

You can review profile settings using the API `get_monitor`.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
table = w.tables.get(full_name=f"{catalog}.{schema}.{table_name}")
w.data_quality.get_monitor(object_type="table", object_id=table.table_id)
```
