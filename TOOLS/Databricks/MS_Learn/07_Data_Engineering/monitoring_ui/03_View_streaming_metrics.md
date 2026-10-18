---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitoring_ui/03_View_streaming_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor pipelines in the UI - View streaming metrics

[← Debug a failed pipeline update](<02_Debug_a_failed_pipeline_update.md>) · [overview ↑](<_index.md>) · section 3/3 of [Monitor pipelines in the UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Monitor Lakeflow pipelines in the UI: update progress, email notifications, the pipeline graph, dataset details, update history, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Streaming observability for pipelines is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can view streaming metrics from the data sources supported by Spark Structured Streaming, like Apache Kafka, Amazon Kinesis, Auto Loader, and Delta tables, for each streaming flow in your pipeline. Metrics are displayed as charts in the pipeline UI's right pane and include backlog seconds, backlog bytes, backlog records, and backlog files. The charts display the maximum value aggregated by minute and a tooltip shows maximum values when you hover over the chart. The data is limited to the last 48 hours from the current time.

Tables in your pipeline with streaming metrics available display the ![LDP Chart Icon](<../../_media/dlt_chart_icon_ab33b8_716c66.png>) icon when viewing the pipeline graph in the UI **Graph** view. To view the streaming metrics, click the ![LDP Chart Icon](<../../_media/dlt_chart_icon_ab33b8_716c66.png>) to display the streaming metric chart in the **Flows** tab in the right pane. You can also apply a filter to view only tables with streaming metrics by clicking **List** and then clicking **Has streaming metrics**.

Each streaming source supports only specific metrics. Metrics not supported by a streaming source are not available to view in the UI. The following table shows the metrics available for supported streaming sources:

| source | backlog bytes | backlog records | backlog seconds | backlog files |
| --- | --- | --- | --- | --- |
| Kafka | ✓ | ✓ |  |  |
| Kinesis | ✓ |  | ✓ |  |
| Delta | ✓ |  |  | ✓ |
| Auto Loader | ✓ |  |  | ✓ |
| Google Pub/Sub | ✓ | ✓ |  |  |
