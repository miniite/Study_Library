---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor pipelines

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/observability)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor Lakeflow pipelines using the pipeline UI, the event log, query history, and event hooks to track updates, data quality, lineage, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/observability](https://learn.microsoft.com/en-us/azure/databricks/ldp/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor Lakeflow pipelines using the built-in pipeline UI, the event log, query history, and custom event hooks. These features track update progress, data quality, lineage, and streaming metrics.

Pipeline monitoring works in three layers, from a quick glance to deep programmatic queries:

- The **Jobs & Pipelines list** is the fastest check. It shows the result of the last five runs as status indicators next to each pipeline, so you can tell at a glance whether recent runs succeeded, failed, or are still running.
- The **pipeline monitoring UI** shows the pipeline graph color-coded by status, per-table row counts and data quality metrics, update history, and streaming backlog metrics for the selected update. See [Monitor pipelines in the UI](<monitoring_ui/_index.md>).
- The **event log** is the ground truth underneath both. It's a structured Delta table that you query for anything programmatic or historical, such as update outcomes, data quality trends, and resource usage. See [Pipeline event log](<monitor_event_logs/_index.md>).
- The **`pipeline_events` system table** ([Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)) aggregates events across all pipelines across all workspaces in a region, so you can track fleet-wide health and trends with SQL. See [Monitor and query events](<monitor_and_query_events.md>).

To alert on pipeline events, configure notifications. Set notifications directly on a pipeline when it runs on its own schedule, or as [job notifications](<notifications.md>) when the pipeline runs inside a Lakeflow Job. See [Add email notifications for pipeline events](<monitoring_ui/_index.md>).

| Topic | Description |
| --- | --- |
| [Monitor using the UI](<monitoring_ui/_index.md>) | Observe the progress and status of pipeline updates, and alert on the success or failure. View metrics for streaming sources, like Apache Kafka and Auto Loader. |
| [Monitor and query events](<monitor_and_query_events.md>) (Beta) | Track the health of all pipelines across all workspaces in a region with the pipeline events system table. |
| [Event log](<monitor_event_logs/_index.md>) | Extract detailed information on pipeline updates such as data lineage, data quality metrics, and resource usage using the pipeline event log. Additionally, see the [schema for the event log](<monitor_event_log_schema/_index.md>). |
| [Query history](<query_history.md>) | Inspect and diagnose query performance by looking at the query history. |
| [Custom monitoring](<event_hooks.md>) | Define custom actions to take when specific events occur using event hooks. |

Additionally, there are troubleshooting topics for specific scenarios.

| Topic | Description |
| --- | --- |
| [Recover a pipeline from streaming checkpoint failure](<recover_streaming/_index.md>) | Recover a pipeline that has an invalid or corrupted streaming checkpoint. |
| [Fix high initialization times in pipelines](<fix_high_init.md>) | Fix high initialization times for a pipeline by splitting and load balancing flows across pipelines. |
