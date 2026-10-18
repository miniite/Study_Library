---
id: "TOOLS/Databricks/MS_Learn/25_Administration/mlflow/02_Table_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow system tables reference - Table schemas

[← Available tables](<01_Available_tables.md>) · [Sharing access with users →](<03_Sharing_access_with_users.md>) · section 2/4 of [MLflow system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn to use the MLflow system tables to query experiment run metadata in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Below are the table schemas with descriptions and example data.

![ER diagram](<../../_media/er_diagram_b5224a_0e5f2a.svg>)

### `system.mlflow.experiments_latest`

| Column name | Data type | Description | Example | Nullable |
| --- | --- | --- | --- | --- |
| `account_id` | string | The ID of the account containing the MLflow experiment | `"bd59efba-4444-4444-443f-44444449203"` | No |
| `update_time` | timestamp | The system time when the experiment was last updated | `2024-06-27T00:58:57.000+00:00` | No |
| `delete_time` | timestamp | The system time when the MLflow experiment was soft-deleted by the user | `2024-07-02T12:42:59.000+00:00` | Yes |
| `experiment_id` | string | The ID of the MLflow experiment | `"2667956459304720"` | No |
| `workspace_id` | string | The ID of the workspace containing the MLflow experiment | `"6051921418418893"` | No |
| `name` | string | User-provided name of the experiment | `"/Users/first.last@databricks.com/myexperiment"` | No |
| `create_time` | timestamp | The system time when the experiment was created | `2024-06-27T00:58:57.000+00:00` | No |

### `system.mlflow.runs_latest`

| Column name | Data type | Description | Example | Nullable |
| --- | --- | --- | --- | --- |
| `account_id` | string | The ID of the account containing the MLflow run | `"bd59efba-4444-4444-443f-44444449203"` | No |
| `update_time` | timestamp | The system time when the run was last updated | `2024-06-27T00:58:57.000+00:00` | No |
| `delete_time` | timestamp | The system time when the MLflow run was soft-deleted by the user | `2024-07-02T12:42:59.000+00:00` | Yes |
| `workspace_id` | string | The ID of the workspace containing the MLflow run | `"6051921418418893"` | No |
| `run_id` | string | The ID of the MLflow run | `"7716d750d279487c95f64a75bff2ad56"` | No |
| `experiment_id` | string | The ID of the MLflow experiment containing the MLflow run | `"2667956459304720"` | No |
| `created_by` | string | The name of the Databricks principal, user, or group that created the MLflow run | `"<user>@<domain-name>"` | Yes |
| `start_time` | timestamp | The user-specified time when the MLflow run started | `2024-06-27T00:58:57.000+00:00` | No |
| `end_time` | timestamp | The user-specified time when the MLflow run ended | `2024-07-02T12:42:59.000+00:00` | Yes |
| `run_name` | string | The name of the MLflow run | `"wistful-deer-932"`, `"my-xgboost-training-run"` | No |
| `status` | string | The execution status of the MLflow run | `"FINISHED"` | No |
| `params` | map<string, string> | Key-value parameters of the MLflow run | `{"n_layers": "5", "batch_size": "64", "optimizer": "Adam"}` | No |
| `tags` | map<string, string> | Key-value tags set on the MLflow run | `{"ready_for_review": "true"}` | No |
| `aggregated_metrics` | list<struct<string, double, double, double>> | An aggregated view summarizing the metrics in the run\_metrics\_history | `[{"metric_name": "training_accuracy", "latest_value": 0.97, "min_value": 0.8, "max_value": 1.0}, ...]` | No |
| `aggregated_metrics.metric_name` | string | The user-specified name of the metric | `"training_accuracy"` | No |
| `aggregated_metrics.latest_value` | double | The latest value of the metric\_name in the time series of this (run, metric\_name) combination in run\_metrics\_history | `0.97` | No |
| `aggregated_metrics.max_value` | double | The maximum value of the metric\_name in the time series of this (run, metric\_name) combination in run\_metrics\_history. If any NaN value was recorded for a metric, the value will be NaN | `1.0` | No |
| `aggregated_metrics.min_value` | double | The minimum value of the metric\_name in the time series of this (run, metric\_name) combination in run\_metrics\_history. If any NaN value was recorded for a metric, the value will be NaN | `0.8` | No |

### `system.mlflow.run_metrics_history`

| Column name | Data type | Description | Example | Nullable |
| --- | --- | --- | --- | --- |
| `account_id` | string | The ID of the account containing the MLflow run to which the metric was logged | `"bd59efba-4444-4444-443f-44444449203"` | No |
| `insert_time` | timestamp | The system time when the metric was inserted | `2024-06-27T00:58:57.000+00:00` | No |
| `record_id` | string | A unique identifier of the metric to distinguish between identical values | `"Ae1mDT5gFMSUwb+UUTuXMQ=="` | No |
| `workspace_id` | string | The ID of the workspace containing the MLflow run to which the metric was logged | `"6051921418418893"` | No |
| `experiment_id` | string | The ID of the MLflow experiment containing the MLflow run to which the metric was logged | `"2667956459304720"` | No |
| `run_id` | string | The ID of the MLflow run to which the metric was logged | `"7716d750d279487c95f64a75bff2ad56"` | No |
| `metric_name` | string | The metric name | `"training_accuracy"` | No |
| `metric_time` | timestamp | The user-specified time when the metric was computed | `2024-06-27T00:55:54.1231+00:00` | No |
| `metric_step` | bigint | The step (for example, epoch) of model training or agent development at which the metric was logged | `10` | No |
| `metric_value` | double | The metric value | `0.97` | No |
