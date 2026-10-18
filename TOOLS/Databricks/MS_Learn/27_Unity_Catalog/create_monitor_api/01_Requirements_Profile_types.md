---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_monitor_api/01_Requirements_Profile_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a data profile using the API - Requirements + Profile types

[← overview](<_index.md>) · [Refresh and view results →](<02_Refresh_and_view_results.md>) · section 1/4 of [Create a data profile using the API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Deprecated. Learn how to use the legacy quality\_monitors API to create a data profile for a table. Learn about the types of profiles available.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use the most recent version of the API, use the following command at the beginning of your notebook to install the Python client:

```python
%pip install "databricks-sdk>=0.68.0"
```

To authenticate to use the Databricks SDK in your environment, see [Authentication](https://databricks-sdk-py.readthedocs.io/en/latest/authentication.html).

When you create a profile, you select one of the following profile types: `TimeSeries`, `InferenceLog`, or `Snapshot`. This section briefly describes each option. For details, see the [data profiling SDK reference](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/dataquality/data_quality.html) or the [REST API reference](https://docs.databricks.com/api/workspace/dataquality).

Note

- When you first create a time series or inference profile, Databricks analyzes only data from the 30 days prior to its creation. After the profile is created, all new data is processed.
- Profiles defined on materialized views do not support incremental processing.

Tip

For `TimeSeries` and `Inference` profiles, it's a best practice to enable change data feed (CDF) on your table. When CDF is enabled, only newly appended data is processed, rather than re-processing the entire table every refresh. This makes execution more efficient and reduces costs as you scale across many tables.

### `TimeSeries` profile

A `TimeSeries` profile compares data distributions across time windows. For a `TimeSeries` profile, you must provide the following:

- A timestamp column (`timestamp_column`). The timestamp column data type must be either `TIMESTAMP` or a type that can be converted to timestamps using the `to_timestamp` [PySpark function](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.to_timestamp.html).
- The set of `granularities` over which to calculate metrics. The following granularities are available:
  - AGGREGATION\_GRANULARITY\_5\_MINUTES
  - AGGREGATION\_GRANULARITY\_30\_MINUTES
  - AGGREGATION\_GRANULARITY\_1\_HOUR
  - AGGREGATION\_GRANULARITY\_1\_DAY
  - AGGREGATION\_GRANULARITY\_1\_WEEK
  - AGGREGATION\_GRANULARITY\_2\_WEEKS
  - AGGREGATION\_GRANULARITY\_3\_WEEKS
  - AGGREGATION\_GRANULARITY\_4\_WEEKS
  - AGGREGATION\_GRANULARITY\_1\_MONTH
  - AGGREGATION\_GRANULARITY\_1\_YEAR

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.dataquality import Monitor, DataProfilingConfig, TimeSeriesConfig, AggregationGranularity, DataProfilingStatus, RefreshState, Refresh

w = WorkspaceClient()

schema = w.schemas.get(full_name=f"{catalog}.{schema}")
table = w.tables.get(full_name=f"{catalog}.{schema}.{table_name}")

config = DataProfilingConfig(
 output_schema_id=schema.schema_id,
 assets_dir=f"/Workspace/Users/{username}/databricks_quality_monitoring/{TABLE_NAME}",
 time_series=TimeSeriesConfig(
    timestamp_column="ts",
    granularities=[AggregationGranularity.AGGREGATION_GRANULARITY_1_DAY]),
 slicing_exprs=["type='Red'"]
)

info = w.data_quality.create_monitor(
   monitor=Monitor(
     object_type="table",     # object_type is always "table" for data profiling
     object_id=table.table_id,
     data_profiling_config=config,
   ),
)
```

### `InferenceLog` profile

An `InferenceLog` profile is similar to a `TimeSeries` profile but also includes model quality metrics. `InferenceLog` profiles use the following parameters:

| Parameter | Description |
| --- | --- |
| `problem_type` | `MonitorInferenceLogProblemType.PROBLEM_TYPE_CLASSIFICATION` or `MonitorInferenceLogProblemType.PROBLEM_TYPE_REGRESSION` |
| `prediction_column` | Column containing the model's predicted values. |
| `timestamp_column` | Column containing the timestamp of the inference request. |
| `model_id_column` | Column containing the id of the model used for prediction. |
| `granularities` | Determines how to partition the data in windows across time. See [`TimeSeries` profile](#timeseries) for available values. |
| `label_column` | (Optional) Column containing the ground truth for model predictions. |

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.dataquality import Monitor, DataProfilingConfig, InferenceLogConfig, InferenceProblemType, AggregationGranularity, DataProfilingStatus, RefreshState, Refresh

w = WorkspaceClient()

schema = w.schemas.get(full_name=f"{catalog}.{schema}")
table = w.tables.get(full_name=f"{catalog}.{schema}.{table_name}")

config = DataProfilingConfig(
 output_schema_id=schema.schema_id,
 assets_dir=f"/Workspace/Users/{username}/databricks_quality_monitoring/{TABLE_NAME}",
 inference_log=InferenceLogConfig(
    problem_type=InferenceProblemType.INFERENCE_PROBLEM_TYPE_CLASSIFICATION,
    prediction_column="preds",
    model_id_column="model_ver",
    label_column="label", # optional
    timestamp_column="ts",
    granularities=[AggregationGranularity.AGGREGATION_GRANULARITY_1_DAY])
)

info = w.data_quality.create_monitor(
   monitor=Monitor(
     object_type="table",
     object_id=table.table_id,
     data_profiling_config=config,
   ),
)
```

For `InferenceLog` profiles, slices are automatically created based on the distinct values of `model_id_col`.

### `Snapshot` profile

In contrast to `TimeSeries`, a `Snapshot` profiles how the full contents of the table change over time. Metrics are calculated over all data in the table, and reflect the table state at each time the profile is refreshed.

Note

The maximum table size for a snapshot profile is 4TB. For larger tables, use time series profiles instead.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.dataquality import Monitor, DataProfilingConfig, SnapshotConfig, DataProfilingStatus, RefreshState, Refresh

w = WorkspaceClient()

schema = w.schemas.get(full_name=f"{catalog}.{schema}")
table = w.tables.get(full_name=f"{catalog}.{schema}.{table_name}")
table_id = table.table_id
table_object_type = "table"

config = DataProfilingConfig(
 output_schema_id=schema.schema_id,
 assets_dir=f"/Workspace/Users/{username}/databricks_quality_monitoring/{TABLE_NAME}",
 snapshot=SnapshotConfig(),
 slicing_exprs=["type='Red'"]
)
```
