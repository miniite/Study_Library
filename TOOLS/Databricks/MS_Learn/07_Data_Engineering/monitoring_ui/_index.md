---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitoring_ui"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor pipelines in the UI

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor Lakeflow pipelines in the UI: update progress, email notifications, the pipeline graph, dataset details, update history, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor Lakeflow pipelines in the Azure Databricks user interface to track update progress, alert on pipeline events, and view streaming source metrics. These built-in features support tasks such as:

- Observing the progress and status of pipeline updates. See [Pipeline details available in the monitoring page](#pipeline-details).
- Alerting on pipeline events such as the success or failure of pipeline updates. See [Add email notifications for pipeline events](#notifications).
- Viewing metrics for streaming sources like Apache Kafka and Auto Loader (Public Preview). See [View streaming metrics](#streaming-observability).

To track the health of all pipelines in your workspace at once with SQL, see [Monitor and query events](<../monitor_and_query_events.md>).

## Sections (read in order)

1. [Add email notifications for pipeline events + View pipelines in the UI](<01_Add_email_notifications_for_pipeli.md>)
2. [Debug a failed pipeline update](<02_Debug_a_failed_pipeline_update.md>)
3. [View streaming metrics](<03_View_streaming_metrics.md>)
