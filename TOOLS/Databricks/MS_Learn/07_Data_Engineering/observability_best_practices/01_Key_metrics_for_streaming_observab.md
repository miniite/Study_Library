---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/observability_best_practices/01_Key_metrics_for_streaming_observab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect - Key metrics for streaming observability

[← overview](<_index.md>) · [Cluster logs and metrics →](<02_Cluster_logs_and_metrics.md>) · section 1/5 of [Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Monitor streaming workloads in Lakeflow Jobs, Lakeflow pipelines, and Lakeflow Connect: key metrics, event log queries, cost tracking, and log export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When operating streaming pipelines, monitor the following key metrics:

| **Metric** | **Purpose** |
| --- | --- |
| **Backpressure** | Monitors the number of files and offsets (sizes). Helps identify bottlenecks and ensures the system can handle incoming data without falling behind. |
| **Throughput** | Tracks the number of messages processed per micro-batch. Assess pipeline efficiency and check that it keeps pace with data ingestion. |
| **Duration** | Measures the average duration of a micro-batch. Indicates processing speed and helps tune batch intervals. |
| **Latency** | Indicates how many records/messages are processed over time. Helps understand end-to-end pipeline delays and optimize for lower latencies. |
| **Cluster utilization** | Reflects CPU and memory usage (%). Ensures efficient resource use and helps scale clusters to meet processing demands. |
| **Network** | Measures data transferred and received. Useful for identifying network bottlenecks and improving data transfer performance. |
| **Checkpoint** | Identifies processed data and offsets. Ensures consistency and enables fault tolerance during failures. |
| **Cost** | Shows a streaming application's hourly, daily, and monthly costs. Aids in budgeting and resource optimization. |
| **Lineage** | Displays datasets and layers created in the streaming application. Facilitates data transformation, tracking, quality assurance, and debugging. |
