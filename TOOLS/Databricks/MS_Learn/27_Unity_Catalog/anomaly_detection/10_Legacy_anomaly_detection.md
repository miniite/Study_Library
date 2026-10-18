---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/10_Legacy_anomaly_detection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - Legacy anomaly detection

[← Table quality details](<09_Table_quality_details.md>) · [overview ↑](<_index.md>) · section 10/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections cover two legacy features: the data quality dashboard and anomaly detection job configuration. The current version of anomaly detection does not include these features. The dashboard has been replaced by the [data quality monitoring results UI](#incidents).

**Data quality dashboard (legacy)**

### Data quality dashboard (legacy)

Note

The data quality monitoring dashboard was available only to legacy users. In the current version, use  [View data quality monitoring results in the UI](#incidents).

The first data quality monitor run creates a dashboard to summarize results and trends derived from the logging table. The dashboard is automatically populated with insights for the scanned schema. A single dashboard is created per workspace at this path: `/Shared/Databricks Quality Monitoring/Data Quality Monitoring`.

#### Quality overview

The **Quality Overview** tab shows a summary of the latest quality status of tables in your schema based on the most recent evaluation.

To get started, you must enter the logging table for the schema you want to analyze to populate the dashboard.

The top section of the dashboard shows an overview of the results of the scan.

![Data quality monitor schema summary in Quality Overview tab of the Dashboard.](<../../_media/anomaly_detection_dashboard_quality_over_3b2b90.png>)

Below the summary is a table listing quality incidents by impact. Any identified root causes are displayed in the `root_cause_analysis` column.

![Quality incidents by impact in Quality Overview tab of the Dashboard.](<../../_media/anomaly_detection_dashboard_quality_over_5e460f.png>)

Below the quality incident table is a table of identified static tables that have not been updated in a long time.

**Set parameters for freshness and completeness evaluation (legacy)**

### Set parameters for freshness and completeness evaluation (legacy)

Note

Starting from July 21, 2025, configuration of the job parameters is not supported for new customers. If you need to configure the job settings, contact Databricks.

To edit the parameters that control the job, such as how often the job runs or the name of the logged results table, you must edit the job parameters on the **Tasks** tab of the job page.

![Jobs page showing anomaly detection job.](<../../_media/anomaly_detection_job_tasks_c1c09f_53bfb2.png>)

The following sections describe specific settings. For information about how to set task parameters, see [Configure task parameters](<../../07_Data_Engineering/task_parameters.md>).

#### Schedule and notifications (legacy)

To customize the schedule for the job, or to set up notifications, use the **Schedules & Triggers** settings on the jobs page. See [Automate jobs with schedules and triggers](<../../07_Data_Engineering/triggers.md>).

#### Name of logging table (legacy)

To change the name of the logging table, or save the table in a different schema, edit the job task parameter `logging_table_name` and specify the desired name. To save the logging table in a different schema, specify the full 3-level name.

#### Customize `freshness` and `completeness` evaluations (legacy)

All of the parameters in this section are optional. By default, anomaly detection determines thresholds based on an analysis of the table's history.

These parameters are fields inside the task parameter `metric_configs`. The format of `metric_configs` is a JSON string with the following default values:

```json
[
  {
    "disable_check": false,
    "tables_to_skip": null,
    "tables_to_scan": null,
    "table_threshold_overrides": null,
    "table_latency_threshold_overrides": null,
    "static_table_threshold_override": null,
    "event_timestamp_col_names": null,
    "metric_type": "FreshnessConfig"
  },
  {
    "disable_check": true,
    "tables_to_skip": null,
    "tables_to_scan": null,
    "table_threshold_overrides": null,
    "metric_type": "CompletenessConfig"
  }
]
```

The following parameters can be used for both `freshness` and `completeness` evaluations.

| Field name | Description | Example |
| --- | --- | --- |
| `tables_to_scan` | Only the specified tables are scanned. | `["table_to_scan", "another_table_to_scan"]` |
| `tables_to_skip` | The specified tables are skipped during the scan. | `["table_to_skip"]` |
| `disable_check` | Scan is not run. Use this parameter if you want to disable only the `freshness` scan or only the `completeness` scan. | `true`, `false` |

The following parameters apply only to the `freshness` evaluation:

| Field name | Description | Example |
| --- | --- | --- |
| `event_timestamp_col_names` | List of timestamp columns tables in your schema might have. If a table has one of these columns, it is marked `Unhealthy` if the maximum value of this column is exceeded. Using this parameter might increase evaluation time and cost. | `["timestamp", "date"]` |
| `table_threshold_overrides` | A dictionary consisting of table names and thresholds (in seconds) that specify the maximum interval since the last table update before marking a table as `Unhealthy`. | `{"table_0": 86400}` |
| `table_latency_threshold_overrides` | A dictionary consisting of table names and latency thresholds (in seconds) that specify the maximum interval since the last timestamp in the table before marking a table as `Unhealthy`. | `{"table_1": 3600}` |
| `static_table_threshold_override` | Amount of time (in seconds) before a table is considered as a static table (that is, one that is no longer updated). | `2592000` |

The following parameter applies only to the `completeness` evaluation:

| Field name | Description | Example |
| --- | --- | --- |
| `table_threshold_overrides` | A dictionary consisting of table names and row volume thresholds (specified as integers). If the number of rows added to a table over the previous 24 hours is less than the specified threshold, the table is marked `Unhealthy`. | `{"table_0": 1000}` |
