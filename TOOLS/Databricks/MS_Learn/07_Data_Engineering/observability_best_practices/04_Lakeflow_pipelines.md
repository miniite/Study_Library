---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/observability_best_practices/04_Lakeflow_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect - Lakeflow pipelines

[← System tables](<03_System_tables.md>) · [Lakeflow Jobs →](<05_Lakeflow_Jobs.md>) · section 4/5 of [Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Monitor streaming workloads in Lakeflow Jobs, Lakeflow pipelines, and Lakeflow Connect: key metrics, event log queries, cost tracking, and log export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Lakeflow pipelines event log captures a comprehensive record of all pipeline events, including:

- Audit logs.
- Data quality checks.
- Pipeline progress.
- Data lineage.

The event log is automatically enabled for all Lakeflow pipelines and can be accessed via:

- **Pipeline UI**: View logs directly.
- **Pipelines API**: Programmatic access.
- **Direct query**: Query the event log table.

For more information, see [event log schema for Lakeflow pipelines](<../monitor_event_log_schema/_index.md>).

### Example queries

These example queries help monitor the performance and health of pipelines by providing key metrics such as batch duration, throughput, backpressure, and resource utilization.

Each query reads from `event_log_raw`, a view over your pipeline's event log table. To create it, see [Query the event log](<../monitor_event_logs/_index.md>).

#### Average batch duration

This query calculates the average duration of batches processed by the pipeline.

```sql
SELECT
  (max_t - min_t) / batch_count as avg_batch_duration_seconds,
  batch_count,
  min_t,
  max_t,
  date_hr,
  message
FROM
  -- /60 for minutes
  (
    SELECT
      count(*) as batch_count,
      unix_timestamp(
        min(timestamp)
      ) as min_t,
      unix_timestamp(
        max(timestamp)
      ) as max_t,
      date_format(timestamp, 'yyyy-MM-dd:HH') as date_hr,
      message
    FROM
      event_log_raw
    WHERE
      event_type = 'flow_progress'
      AND level IN ('INFO', 'METRICS')
    GROUP BY
      date_hr,
      message
  )
ORDER BY
  date_hr desc
```

#### Average throughput

This query calculates the average throughput of the pipeline in terms of processed rows per second.

```sql
SELECT
  (max_t - min_t) / total_rows as avg_throughput_rps,
  total_rows,
  min_t,
  max_t,
  date_hr,
  message
FROM
  -- /60 for minutes
  (
    SELECT
      sum(
        details:flow_progress:metrics:num_output_rows
      ) as total_rows,
      unix_timestamp(
        min(timestamp)
      ) as min_t,
      unix_timestamp(
        max(timestamp)
      ) as max_t,
      date_format(timestamp, 'yyyy-MM-dd:HH') as date_hr,
      message
    FROM
      event_log_raw
    WHERE
      event_type = 'flow_progress'
      AND level IN ('INFO', 'METRICS')
    GROUP BY
      date_hr,
      message
  )
ORDER BY
  date_hr desc
```

#### Backpressure

This query measures the pipeline's backpressure by checking the data backlog.

```sql
SELECT
  timestamp,
  DOUBLE(
    details:flow_progress:metrics:backlog_bytes
  ) AS backlog_bytes,
  DOUBLE(
    details:flow_progress:metrics:backlog_files
  ) AS backlog_files
FROM
  event_log_raw
WHERE
  event_type = 'flow_progress'
```

#### Cluster and slots utilization

This query has insights into the utilization of clusters or slots used by the pipeline. Only applies to classic compute clusters. See [Details for cluster\_resources event](<../monitor_event_log_schema/_index.md>).

```sql
SELECT
  date_trunc("hour", timestamp) AS hour,
  AVG (
    DOUBLE (
      details:cluster_resources:num_task_slots
    )
  ) AS num_task_slots,
  AVG (
    DOUBLE (
      details:cluster_resources:avg_num_task_slots
    )
  ) AS avg_num_task_slots,
  AVG (
    DOUBLE (
      details:cluster_resources:num_executors
    )
  ) AS num_executors,
  AVG (
    DOUBLE (
      details:cluster_resources:avg_task_slot_utilization
    )
  ) AS avg_utilization,
  AVG (
    DOUBLE (
      details:cluster_resources:avg_num_queued_tasks
    )
  ) AS queue_size
FROM
  event_log_raw
WHERE
  details : cluster_resources : avg_num_queued_tasks IS NOT NULL
  AND origin.update_id = (
    SELECT origin.update_id
    FROM event_log_raw
    WHERE event_type = 'create_update'
    ORDER BY timestamp DESC
    LIMIT 1
  )
GROUP BY
  1;
```
