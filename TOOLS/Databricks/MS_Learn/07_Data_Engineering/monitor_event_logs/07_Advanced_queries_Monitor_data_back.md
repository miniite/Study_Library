---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/07_Advanced_queries_Monitor_data_back"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Advanced queries - Monitor data backlog for optimizing streaming duration

[← Advanced queries - Monitor cloud file ingestion with Auto Loader](<06_Advanced_queries_Monitor_cloud_fil.md>) · [Advanced queries - Monitor autoscaling events for optimizing classic compute →](<08_Advanced_queries_Monitor_autoscali.md>) · section 7/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each pipeline tracks how much data is present in the backlog in the `details:flow_progress.metrics.backlog_bytes` object. Events containing backlog metrics have the event type `flow_progress`. The following example queries backlog metrics for the last pipeline update. This assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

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
  Double(details :flow_progress.metrics.backlog_bytes) as backlog
FROM
  event_log_raw,
  latest_update
WHERE
  event_type ='flow_progress'
  AND
  origin.update_id = latest_update.id;
```

Note

The backlog metrics might not be available depending on the pipeline's data source type and Databricks Runtime version.
