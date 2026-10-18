---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/diagnose_job_performance/02_View_metrics_for_streaming_tasks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose Lakeflow Jobs performance - View metrics for streaming tasks

[← View the run breakdown by phase](<01_View_the_run_breakdown_by_phase.md>) · [View query performance metrics for serverless jobs →](<03_View_query_performance_metrics_for.md>) · section 2/3 of [Diagnose Lakeflow Jobs performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Diagnose and reduce Lakeflow Jobs run time using the run breakdown, streaming task metrics, and serverless query performance metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance](https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Streaming observability for Lakeflow Jobs is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The Lakeflow Jobs UI provides streaming observability metrics for streaming workloads on the **Job run details** page. These metrics include backlog seconds, backlog bytes, backlog records, and backlog files for sources supported by Spark Structured Streaming, including Apache Kafka, Amazon Kinesis, Auto Loader, Google Pub/Sub, and Delta tables. When you view the run details for a task, the metrics appear as charts in the right-hand pane. Each chart shows maximum values aggregated by minute, for up to the previous 48 hours.

Each streaming source supports only specific metrics. The UI displays only the metrics that a streaming source supports. The following table shows the metrics available for supported streaming sources:

| source | backlog bytes | backlog records | backlog seconds | backlog files |
| --- | --- | --- | --- | --- |
| Kafka | ✓ | ✓ |  |  |
| Kinesis | ✓ |  | ✓ |  |
| Delta | ✓ |  |  | ✓ |
| Auto Loader | ✓ |  |  | ✓ |
| Google Pub/Sub | ✓ | ✓ |  |  |

You can also specify thresholds for each streaming metric and configure notifications if a stream exceeds a threshold during a task run. See [Configure notifications for slow jobs](<../notifications.md#configure-duration-warning>).

To view streaming metrics for a task run that streams data from one of the supported Structured Streaming sources:

1. On the **Job run details** page, click the task for which you want to view metrics.
2. Click the **Metrics** tab in the **Task run** pane.
3. To open the graph for a metric, click ![Right Caret](<../../_media/down_caret_24da62_1374a9.png>) next to the metric name.
4. To view the metrics for a specific stream, enter the stream ID in the **Filter by stream\_id** text box. You can find the stream ID in the [output](<../monitor/_index.md>) for the job run.
5. To change the time period for the metric graphs, use the time drop-down menu.
6. To move through the streams if the run contains more than ten streams, click **Next** or **Previous**.

### Streaming observability limitations

- Azure Databricks updates metrics every minute unless a run has more than four streams. If a run has more than four streams, Azure Databricks updates the metrics every five minutes.
- Azure Databricks collects metrics only for the first fifty streams in each run.
- Azure Databricks collects metrics at one-second intervals. The metrics might not be visible if your `triggerInterval` setting is less than one second.
- Most data sources collect streaming metrics by default. However, for others, you must enable this feature. If your data source isn't collecting streaming metrics, set the `spark.sql.streaming.metricsEnabled` flag to `True`.
