---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log

**Learn page, split into 12 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends querying pipeline events with the [`pipeline_events` system table](<../monitor_and_query_events.md>), which contains events for all pipelines across the workspaces in a region. The system table is in Beta.

The pipeline event log contains all information related to a pipeline, including audit logs, data quality checks, pipeline progress, and data lineage. You can use the event log to track, understand, and monitor the state of your data pipelines.

You can view event log entries in the pipeline monitoring [user interface](<../monitoring_ui/_index.md>), the [Pipelines REST API](https://docs.databricks.com/api/workspace/pipelines), or by directly querying the event log. This section focuses on querying the event log directly.

You can also define custom actions to run when events are logged, for example, sending alerts, with [event hooks](<../event_hooks.md>).

Important

Do not delete the event log or the parent catalog or schema where the event log is published. Deleting the event log might result in your pipeline failing to update during future runs.

For full details of the event log schema, see [Pipeline event log schema](<../monitor_event_log_schema/_index.md>).

## Sections (read in order)

1. [Query the event log](<01_Query_the_event_log.md>)
2. [Basic query examples](<02_Basic_query_examples.md>)
3. [Advanced queries - Query metrics for all flows in a pipeline](<03_Advanced_queries_Query_metrics_for.md>)
4. [Advanced queries - Query data quality or expectations metrics](<04_Advanced_queries_Query_data_qualit.md>)
5. [Advanced queries - Query lineage information](<05_Advanced_queries_Query_lineage_inf.md>)
6. [Advanced queries - Monitor cloud file ingestion with Auto Loader](<06_Advanced_queries_Monitor_cloud_fil.md>)
7. [Advanced queries - Monitor data backlog for optimizing streaming duration](<07_Advanced_queries_Monitor_data_back.md>)
8. [Advanced queries - Monitor autoscaling events for optimizing classic compute](<08_Advanced_queries_Monitor_autoscali.md>)
9. [Advanced queries - Monitor compute resource utilization for classic compute](<09_Advanced_queries_Monitor_compute_r.md>)
10. [Advanced queries - Monitor pipeline streaming metrics](<10_Advanced_queries_Monitor_pipeline.md>)
11. [Audit pipelines](<11_Audit_pipelines.md>)
12. [Query user actions in the event log](<12_Query_user_actions_in_the_event_lo.md>)
