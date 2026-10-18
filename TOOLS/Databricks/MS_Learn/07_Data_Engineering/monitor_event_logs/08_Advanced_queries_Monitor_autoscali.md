---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/08_Advanced_queries_Monitor_autoscali"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Advanced queries - Monitor autoscaling events for optimizing classic compute

[← Advanced queries - Monitor data backlog for optimizing streaming duration](<07_Advanced_queries_Monitor_data_back.md>) · [Advanced queries - Monitor compute resource utilization for classic compute →](<09_Advanced_queries_Monitor_compute_r.md>) · section 8/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For pipelines that use classic compute (in other words, do not use serverless compute), the event log captures cluster resizes when enhanced autoscaling is enabled in your pipelines. Events containing information about enhanced autoscaling have the event type `autoscale`. The cluster resizing request information is stored in the `details:autoscale` object.

The following example queries the enhanced autoscaling cluster resize requests for the last pipeline update. This assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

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
  Double(
    case
      when details :autoscale.status = 'RESIZING' then details :autoscale.requested_num_executors
      else null
    end
  ) as starting_num_executors,
  Double(
    case
      when details :autoscale.status = 'SUCCEEDED' then details :autoscale.requested_num_executors
      else null
    end
  ) as succeeded_num_executors,
  Double(
    case
      when details :autoscale.status = 'PARTIALLY_SUCCEEDED' then details :autoscale.requested_num_executors
      else null
    end
  ) as partially_succeeded_num_executors,
  Double(
    case
      when details :autoscale.status = 'FAILED' then details :autoscale.requested_num_executors
      else null
    end
  ) as failed_num_executors
FROM
  event_log_raw,
  latest_update
WHERE
  event_type = 'autoscale'
  AND
  origin.update_id = latest_update.id
```
