---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/10_Monitor_your_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Monitor your pipelines

[← Optimize pipeline performance](<09_Optimize_pipeline_performance.md>) · [Use serverless compute →](<11_Use_serverless_compute.md>) · section 10/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The pipeline event log is the primary observability primitive in pipelines. Every pipeline run writes structured records to the event log covering execution progress, data quality expectation results, data lineage, and error details. The event log is a Delta table that you can query directly.

To query the event log without knowing the underlying storage path, use the `event_log()` table-valued function on a shared cluster or SQL warehouse:

```sql
SELECT * FROM event_log('<pipeline-id>')
WHERE event_type = 'flow_progress'
ORDER BY timestamp DESC
LIMIT 100;
```

Build data quality dashboards by querying the event log for the expectation metrics. The `details` column contains a nested JSON structure with pass/fail counts for each constraint, which you can use to track quality trends over time and alert on regressions.

For event-driven alerting, use event hooks to trigger custom webhooks or notification services (such as Slack or PagerDuty) when a pipeline fails or when a data quality threshold is breached. Event hooks are Python functions that run in response to pipeline events.

For more information, see [Monitor pipelines](<../observability.md>), [Pipeline event log](<../monitor_event_logs/_index.md>), and [Define custom monitoring of pipelines with event hooks](<../event_hooks.md>).
