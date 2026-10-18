---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/74_quality_monitor_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - quality\_monitor (Unity Catalog)

[← postgres\_synced\_table](<73_postgres_synced_table.md>) · [registered\_model (Unity Catalog) →](<75_registered_model_Unity_Catalog.md>) · section 74/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 74/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The quality\_monitor resource allows you to define a Unity Catalog [table monitor](https://docs.databricks.com/api/workspace/qualitymonitors/create). For information about monitors, see [Data profiling](<../../27_Unity_Catalog/data_profiling/_index.md>).

Quality monitors are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.quality\_monitors](https://databricks.github.io/cli/python/databricks.bundles.quality_monitors.html).

```yaml
quality_monitors:
  <quality_monitor-name>:
    <quality_monitor-field-name>: <quality_monitor-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `assets_dir` | String | The directory to store monitoring assets (e.g. dashboard, metric tables). |
| `baseline_table_name` | String | Name of the baseline table from which drift metrics are computed from. Columns in the monitored table should also be present in the baseline table. |
| `custom_metrics` | Sequence | Custom metrics to compute on the monitored table. These can be aggregate metrics, derived metrics (from already computed aggregate metrics), or drift metrics (comparing metrics across time windows). See [custom\_metrics](#quality_monitor-custom_metrics). |
| `inference_log` | Map | Configuration for monitoring inference logs. See [inference\_log](#quality_monitor-inference_log). |
| `latest_monitor_failure_msg` | String | The latest error message for a monitor failure. This is a read-only field that is populated when a monitor fails. *Added in Databricks CLI version 0.264.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `notifications` | Map | The notification settings for the monitor. See [notifications](#quality_monitor-notifications). |
| `output_schema_name` | String | Schema where output metric tables are created. |
| `schedule` | Map | The schedule for automatically updating and refreshing metric tables. See [schedule](#quality_monitor-schedule). |
| `skip_builtin_dashboard` | Boolean | Whether to skip creating a default dashboard summarizing data quality metrics. |
| `slicing_exprs` | Sequence | List of column expressions to slice data with for targeted analysis. The data is grouped by each expression independently, resulting in a separate slice for each predicate and its complements. For high-cardinality columns, only the top 100 unique values by frequency will generate slices. |
| `snapshot` | Map | Configuration for monitoring snapshot tables. See [snapshot](#quality_monitor-snapshot). |
| `table_name` | String | The full name of the table. *Added in Databricks CLI version 0.235.0* |
| `time_series` | Map | Configuration for monitoring time series tables. See [time\_series](#quality_monitor-time_series). |
| `warehouse_id` | String | Optional argument to specify the warehouse for dashboard creation. If not specified, the first running warehouse will be used. |

### quality\_monitor.custom\_metrics

**`Type: Sequence`**

A list of custom metric definitions.

Each item in the list is a `CustomMetric`:

| Key | Type | Description |
| --- | --- | --- |
| `definition` | String | Jinja template for a SQL expression that specifies how to compute the metric. See [create metric definition](https://docs.databricks.com/en/lakehouse-monitoring/custom-metrics.html#create-definition). |
| `input_columns` | Sequence | A list of column names in the input table the metric should be computed for. Can use `:table` to indicate that the metric needs information from multiple columns. |
| `name` | String | Name of the metric in the output tables. |
| `output_data_type` | String | The output type of the custom metric. |
| `type` | String | Can only be one of `CUSTOM_METRIC_TYPE_AGGREGATE`, `CUSTOM_METRIC_TYPE_DERIVED`, or `CUSTOM_METRIC_TYPE_DRIFT`. The `CUSTOM_METRIC_TYPE_AGGREGATE` and `CUSTOM_METRIC_TYPE_DERIVED` metrics are computed on a single table, whereas the `CUSTOM_METRIC_TYPE_DRIFT` compare metrics across baseline and input table, or across the two consecutive time windows.   - CUSTOM\_METRIC\_TYPE\_AGGREGATE: only depend on the existing columns in your table - CUSTOM\_METRIC\_TYPE\_DERIVED: depend on previously computed aggregate metrics - CUSTOM\_METRIC\_TYPE\_DRIFT: depend on previously computed aggregate or derived metrics |

### quality\_monitor.inference\_log

**`Type: Map`**

Configuration for monitoring inference logs.

| Key | Type | Description |
| --- | --- | --- |
| `granularities` | Sequence | The time granularities for aggregating inference logs (for example, `["1 day"]`). |
| `model_id_col` | String | The name of the column containing the model ID. |
| `prediction_col` | String | The name of the column containing the prediction. |
| `timestamp_col` | String | The name of the column containing the timestamp. |
| `problem_type` | String | The type of ML problem. Valid values include `PROBLEM_TYPE_CLASSIFICATION`, `PROBLEM_TYPE_REGRESSION`. |
| `label_col` | String | The name of the column containing the label (ground truth). |
| `prediction_proba_col` | String | The name of the column containing the prediction probabilities. |

### quality\_monitor.notifications

**`Type: Map`**

Notification settings for the monitor.

| Key | Type | Description |
| --- | --- | --- |
| `on_failure` | Map | Notification settings when the monitor fails. See [on\_failure](#quality_monitor-notifications-on_failure). |
| `on_new_classification_tag_detected` | Map | Notification settings when new classification tags are detected. See [on\_new\_classification\_tag\_detected](#quality_monitor-notifications-on_new_classification_tag_detected). |

#### quality\_monitor.notifications.on\_failure

**`Type: Map`**

Notification settings when the monitor fails.

| Key | Type | Description |
| --- | --- | --- |
| `email_addresses` | Sequence | A list of email addresses to notify on monitor failure. |

#### quality\_monitor.notifications.on\_new\_classification\_tag\_detected

**`Type: Map`**

Notification settings when new classification tags are detected.

| Key | Type | Description |
| --- | --- | --- |
| `email_addresses` | Sequence | A list of email addresses to notify when new classification tags are detected. |

### quality\_monitor.schedule

**`Type: Map`**

Schedule for automatically updating and refreshing metric tables.

| Key | Type | Description |
| --- | --- | --- |
| `quartz_cron_expression` | String | A Cron expression using Quartz syntax. For example, `0 0 8 * * ?` runs every day at 8:00 AM. |
| `timezone_id` | String | The timezone for the schedule (for example, `UTC`, `America/Los_Angeles`). |
| `pause_status` | String | Whether the schedule is paused. Valid values: `PAUSED`, `UNPAUSED`. |

### quality\_monitor.snapshot

**`Type: Map`**

Configuration for monitoring snapshot tables.

### quality\_monitor.time\_series

Configuration for monitoring time series tables.

| Key | Type | Description |
| --- | --- | --- |
| `granularities` | Sequence | The time granularities for aggregating time series data (for example, `["30 minutes"]`). |
| `timestamp_col` | String | The name of the column containing the timestamp. |

#### Examples

The following examples define quality monitors for [InferenceLog](<../../27_Unity_Catalog/create_monitor_api/_index.md>), [TimeSeries](<../../27_Unity_Catalog/create_monitor_api/_index.md>), and [Snapshot](<../../27_Unity_Catalog/create_monitor_api/_index.md>) profile types.

```yaml
# InferenceLog profile type
resources:
  quality_monitors:
    my_quality_monitor:
      table_name: dev.mlops_schema.predictions
      output_schema_name: ${bundle.target}.mlops_schema
      assets_dir: /Workspace/Users/${workspace.current_user.userName}/databricks_lakehouse_monitoring
      inference_log:
        granularities: [1 day]
        model_id_col: model_id
        prediction_col: prediction
        label_col: price
        problem_type: PROBLEM_TYPE_REGRESSION
        timestamp_col: timestamp
      schedule:
        quartz_cron_expression: 0 0 8 * * ? # Run Every day at 8am
        timezone_id: UTC
```

```yaml
# TimeSeries profile type
resources:
  quality_monitors:
    my_quality_monitor:
      table_name: dev.mlops_schema.predictions
      output_schema_name: ${bundle.target}.mlops_schema
      assets_dir: /Workspace/Users/${workspace.current_user.userName}/databricks_lakehouse_monitoring
      time_series:
        granularities: [30 minutes]
        timestamp_col: timestamp
      schedule:
        quartz_cron_expression: 0 0 8 * * ? # Run Every day at 8am
        timezone_id: UTC
```

```yaml
# Snapshot profile type
resources:
  quality_monitors:
    my_quality_monitor:
      table_name: dev.mlops_schema.predictions
      output_schema_name: ${bundle.target}.mlops_schema
      assets_dir: /Workspace/Users/${workspace.current_user.userName}/databricks_lakehouse_monitoring
      snapshot: {}
      schedule:
        quartz_cron_expression: 0 0 8 * * ? # Run Every day at 8am
        timezone_id: UTC
```

The following example configures a quality monitor and a corresponding model retraining job based on the monitoring:

```yaml
# Quality monitoring workflow
resources:
  quality_monitors:
    mlops_quality_monitor:
      table_name: ${bundle.target}.mlops_demo.predictions
      output_schema_name: ${bundle.target}.mlops_demo
      assets_dir: /Users/${workspace.current_user.userName}/databricks_lakehouse_monitoring
      inference_log:
        granularities: [1 hour]
        model_id_col: model_version
        prediction_col: prediction
        label_col: fare_amount
        problem_type: PROBLEM_TYPE_REGRESSION
        timestamp_col: inference_timestamp
      schedule:
        quartz_cron_expression: 57 0 14 * * ? # refresh monitoring metrics every day at 7 am PT
        timezone_id: UTC
  jobs:
    retraining_job:
      name: ${bundle.target}-mlops_demo-monitoring-retraining-job
      tasks:
        - task_key: monitored_metric_violation_check
          notebook_task:
            notebook_path: ../monitoring/notebooks/MonitoredMetricViolationCheck.py
            base_parameters:
              env: ${bundle.target}
              table_name_under_monitor: ${bundle.target}.mlops_demo.predictions
              metric_to_monitor: r2_score
              metric_violation_threshold: 0.7
              num_evaluation_windows: 24
              num_violation_windows: 5 # 5 out of the past 24 windows have metrics lower than threshold

        - task_key: is_metric_violated
          depends_on:
            - task_key: monitored_metric_violation_check
          condition_task:
            op: EQUAL_TO
            left: '{{tasks.monitored_metric_violation_check.values.is_metric_violated}}'
            right: 'true'

        - task_key: trigger_retraining
          depends_on:
            - task_key: is_metric_violated
              outcome: 'true'
          run_job_task:
            job_id: ${resources.jobs.model_training_job.id}

      schedule:
        quartz_cron_expression: '0 0 15 * * ?' # daily at 8 am PDT
        timezone_id: UTC

      # To get notifications, provide a list of emails to the on_failure argument.
      #
      #  email_notifications:
      #    on_failure:
      #      - someone@example.com
```
