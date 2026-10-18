---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/06_Advanced_queries_Monitor_cloud_fil"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Advanced queries - Monitor cloud file ingestion with Auto Loader

[← Advanced queries - Query lineage information](<05_Advanced_queries_Query_lineage_inf.md>) · [Advanced queries - Monitor data backlog for optimizing streaming duration →](<07_Advanced_queries_Monitor_data_back.md>) · section 6/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines generate events when Auto Loader processes files. For Auto Loader events, the `event_type` is `operation_progress` and the `details:operation_progress:type` is either `AUTO_LOADER_LISTING` or `AUTO_LOADER_BACKFILL`. The `details:operation_progress` object also includes `status`, `duration_ms`, `auto_loader_details:source_path`, and `auto_loader_details:num_files_listed` fields.

The following example queries Auto Loader events for the latest update. This assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

```sql
with latest_update as (
  SELECT origin.update_id as id
    FROM event_log_raw
    WHERE event_type = 'create_update'
    ORDER BY timestamp DESC
    limit 1 -- remove if you want all of the update_ids
)
SELECT
  timestamp,
  details:operation_progress.status,
  details:operation_progress.type,
  details:operation_progress:auto_loader_details
FROM
  event_log_raw,latest_update
WHERE
  event_type like 'operation_progress'
  AND
  origin.update_id = latest_update.id
  AND
  details:operation_progress.type in ('AUTO_LOADER_LISTING', 'AUTO_LOADER_BACKFILL');
```
