---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/observability_best_practices/02_Cluster_logs_and_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect - Cluster logs and metrics

[← Key metrics for streaming observability](<01_Key_metrics_for_streaming_observab.md>) · [System tables →](<03_System_tables.md>) · section 2/5 of [Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Monitor streaming workloads in Lakeflow Jobs, Lakeflow pipelines, and Lakeflow Connect: key metrics, event log queries, cost tracking, and log export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks cluster logs and metrics provide detailed insights into cluster performance and utilization. These logs and metrics include information about CPU, memory, disk I/O, network traffic, and other system metrics. Monitoring these metrics is crucial for optimizing cluster performance, managing resources efficiently, and troubleshooting issues.

Azure Databricks cluster logs and metrics offer detailed insights into cluster performance and resource utilization. These include CPU and memory usage, disk I/O, and network traffic. Monitoring these metrics is critical for:

- Optimizing cluster performance.
- Managing resources efficiently.
- Troubleshooting operational issues.

The metrics can be leveraged through the Databricks UI or exported to personal monitoring tools. See [Notebook example: Datadog metrics](<../../18_Compute/clusters_manage/_index.md>).

### Spark UI

The Spark UI shows detailed information about the progress of jobs and stages, including the number of tasks completed, pending, and failed. This helps you understand the execution flow and identify bottlenecks.

For streaming applications, the [Streaming tab](<../../18_Compute/debugging_spark_ui.md#streaming-tab>) shows metrics such as input rate, processing rate, and batch duration. It helps you monitor your streaming jobs' performance and identify any data ingestion or processing issues.

See [Debugging with the Spark UI](<../../18_Compute/debugging_spark_ui.md>) for more information.

### Compute metrics

The compute metrics help you understand the cluster utilization. As your job runs, you can see how it scales and how your resources are affected. You’ll be able to find memory pressure that could lead to OOM failures or CPU pressure that could cause long delays. Here are the specific metrics you’ll see:

- **Server Load Distribution**: Each node's CPU utilization over the past minute.
- **CPU Utilization**: The percentage of time the CPU spent in various modes (for example, user, system, idle, and iowait).
- **Memory Utilization**: Total memory usage by each mode (for example, used, free, buffer, and cached).
- **Memory Swap Utilization**: Total memory swap usage.
- **Free Filesystem Space**: Total filesystem usage by each mount point.
- **Network Throughput**: The number of bytes received and transmitted through the network by each device.
- **Number of Active Nodes**: The number of active nodes at every timestamp for the given compute.

See [Hardware metric charts](<../../18_Compute/cluster_metrics.md#hardware-metric>) for more information.
