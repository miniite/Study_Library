---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/05_Advanced_queries_Query_lineage_inf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Advanced queries - Query lineage information

[← Advanced queries - Query data quality or expectations metrics](<04_Advanced_queries_Query_data_qualit.md>) · [Advanced queries - Monitor cloud file ingestion with Auto Loader →](<06_Advanced_queries_Monitor_cloud_fil.md>) · section 5/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Events containing information about lineage have the event type `flow_definition`. The `details:flow_definition` object contains the `output_dataset` and `input_datasets` defining each relationship in the graph.

Use the following query to extract the input and output data sets to see lineage information. This assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

```sql
with latest_update as (
  SELECT origin.update_id as id
    FROM event_log_raw
    WHERE event_type = 'create_update'
    ORDER BY timestamp DESC
    limit 1 -- remove if you want all of the update_ids
)
SELECT
  details:flow_definition.output_dataset as flow_name,
  details:flow_definition.input_datasets as input_flow_names,
  details:flow_definition.flow_type as flow_type,
  details:flow_definition.schema, -- the schema of the flow
  details:flow_definition -- overall flow_definition object
FROM event_log_raw inner join latest_update on origin.update_id = latest_update.id
WHERE details:flow_definition IS NOT NULL
ORDER BY timestamp;
```
