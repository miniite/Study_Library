---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_and_query_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-and-query-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and query events

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-and-query-events)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor Lakeflow pipeline health and performance with the pipeline events system table and a prebuilt dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-and-query-events](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-and-query-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every pipeline emits events that capture audit logs, data quality checks, progress, and data lineage. You can query these events from two sources:

- The [`pipeline_events` system table](<../25_Administration/pipeline_events/_index.md>) contains events for all pipelines across the workspaces in a region and is the recommended way to query events. It is in Beta.
- The per-pipeline [event log](<monitor_event_logs/_index.md>) is a Delta table that contains events for a single pipeline.

You query events with standard SQL. To help you get started, this page also provides an example dashboard and common queries for the system table.

## Requirements

To access this system table, users must either:

- Be both a metastore admin and an account admin, or
- Have `USE` and `SELECT` permissions on the system schemas. See [Grant access to system tables](<../25_Administration/system_tables/_index.md>).

## Example dashboard

This example dashboard reads the `pipeline_events` system table to track pipeline updates, flow throughput, backlog, data quality, and errors across every pipeline in a region. Filter every page by pipeline, table, tag, and time range.

![Pipeline status breakdown with error and warning counts](<../_media/pipeline_events_monitoring_pipelines_hea_acdc80.png>)

![Hourly rows changed per pipeline](<../_media/pipeline_events_monitoring_pipelines_met_c70fb5.png>)

![Expectation failures: rows failed and maximum failure percentage over time](<../_media/pipeline_events_monitoring_tables_health_48a72e.png>)

![Hourly backlogged bytes per target table](<../_media/pipeline_events_monitoring_tables_metric_3e2fad.png>)

**Import the dashboard**

1. Download [the dashboard JSON file](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/pipeline_events_system_tables_dashboard.lvdash.json).
2. Import the dashboard into your workspace. For instructions, see [Import a dashboard file](<../16_Business_intelligence/import_export.md#import>).

## Monitoring queries

The following queries from the dashboard demonstrate common pipeline monitoring use cases.

### Latest error per pipeline

This query returns the most recent error for each pipeline that errored in the last 7 days, with the outermost exception.

```sql
SELECT
  workspace_id,
  pipeline_id,
  event_time,
  message,
  error.exceptions[0].error_class AS exception_error_class,
  error.exceptions[0].sql_state   AS exception_sql_state
FROM
  system.lakeflow_pipeline_events_preview.pipeline_events
WHERE
  level = 'ERROR'
  AND event_time >= current_timestamp() - INTERVAL 7 DAYS
QUALIFY
  ROW_NUMBER() OVER (PARTITION BY workspace_id, pipeline_id ORDER BY event_time DESC) = 1
ORDER BY
  event_time DESC
```

### Hourly error rate

This query counts errors per pipeline per hour so you can spot spikes.

```sql
SELECT
  pipeline_id,
  date_trunc('HOUR', event_time) AS hour,
  count(*) AS num_errors
FROM
  system.lakeflow_pipeline_events_preview.pipeline_events
WHERE
  level = 'ERROR'
  AND event_time >= current_timestamp() - INTERVAL 7 DAYS
GROUP BY
  pipeline_id,
  date_trunc('HOUR', event_time)
ORDER BY
  hour DESC
```

### Rows changed per flow

This query sums the rows a flow appended, upserted, and deleted per hour. Each metric is a per-micro-batch count, so summing over the window gives throughput.

```sql
SELECT
  origin.flow_name,
  date_trunc('HOUR', event_time) AS hour,
  SUM(
    ifnull(variant_get(details, '$.flow_progress.metrics.num_output_rows', 'BIGINT'), 0)
    + ifnull(variant_get(details, '$.flow_progress.metrics.num_upserted_rows', 'BIGINT'), 0)
    + ifnull(variant_get(details, '$.flow_progress.metrics.num_deleted_rows', 'BIGINT'), 0)
  ) AS rows_changed
FROM
  system.lakeflow_pipeline_events_preview.pipeline_events
WHERE
  event_type = 'flow_progress'
  AND event_time >= current_timestamp() - INTERVAL 7 DAYS
GROUP BY
  origin.flow_name,
  date_trunc('HOUR', event_time)
ORDER BY
  hour DESC,
  rows_changed DESC
```

### Backlog per flow

This query returns the most recent backlog reading per flow. A `COMPLETED` flow is caught up, so its backlog is reported as `0`.

```sql
WITH latest_flow_progress AS (
  SELECT
    workspace_id,
    pipeline_id,
    origin.flow_name,
    event_time,
    CASE
      WHEN variant_get(details, '$.flow_progress.status', 'STRING') = 'COMPLETED' THEN 0
      ELSE variant_get(details, '$.flow_progress.metrics.backlog_bytes', 'BIGINT')
    END AS backlog_bytes
  FROM
    system.lakeflow_pipeline_events_preview.pipeline_events
  WHERE
    event_type = 'flow_progress'
    AND event_time >= current_timestamp() - INTERVAL 1 HOUR
    AND (
      variant_get(details, '$.flow_progress.metrics.backlog_bytes', 'BIGINT') IS NOT NULL
      OR variant_get(details, '$.flow_progress.status', 'STRING') = 'COMPLETED'
    )
  QUALIFY
    ROW_NUMBER() OVER (PARTITION BY workspace_id, pipeline_id, origin.flow_name ORDER BY event_time DESC) = 1
)
SELECT *
FROM latest_flow_progress
WHERE backlog_bytes > 0
ORDER BY backlog_bytes DESC
```

### Failed expectations by dataset

This query returns expectations that failed records per dataset, per update, in the last day. It keys on the expectation's own `dataset`, which is populated even when the event's `origin.dataset_name` is not.

```sql
SELECT
  pipeline_id,
  update_id,
  coalesce(expectation.dataset, origin.dataset_name) AS dataset_name,
  expectation.name AS expectation_name,
  SUM(expectation.failed_records) AS failed_records
FROM
  system.lakeflow_pipeline_events_preview.pipeline_events
  LATERAL VIEW explode(variant_get(details, '$.flow_progress.data_quality.expectations', 'ARRAY<STRUCT<name:STRING,dataset:STRING,passed_records:BIGINT,failed_records:BIGINT>>')) AS expectation
WHERE
  event_type = 'flow_progress'
  AND event_time >= current_timestamp() - INTERVAL 1 DAY
GROUP BY
  pipeline_id,
  update_id,
  coalesce(expectation.dataset, origin.dataset_name),
  expectation.name
HAVING
  SUM(expectation.failed_records) > 0
ORDER BY
  failed_records DESC
```
