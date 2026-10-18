---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View compute metrics

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-metrics)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to access and read compute metrics in the Databricks UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-metrics](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to use the native compute metrics tool in the Azure Databricks UI to gather key hardware and Spark metrics. The metrics UI is available for all-purpose and jobs compute.

![Cluster metrics for the last 24 hours](<../_media/cluster_metrics_315694_25af38.png>)

Metrics are available in almost real-time with a normal delay of less than one minute. Metrics are stored in Azure Databricks-managed storage, not in the customer's storage.

Serverless compute for notebooks and jobs uses query insights instead of the metrics UI. For more information on serverless compute metrics, see [View query insights](<notebooks.md#serverless-query-insights>).

## Access compute metrics UI

To view the compute metrics UI:

1. Click **Compute** in the sidebar.
2. Click on the compute resource you want to view metrics for.
3. Click the **Metrics** tab.

Hardware metrics for all nodes are shown by default. To view Spark metrics, click the drop-down menu labeled **Hardware** and select **Spark**. You can also select **GPU** if the instance is GPU-enabled.

## Filter metrics by time period

You can view historical metrics by selecting a time range using the date picker filter. Metrics are collected every minute, so you can filter by any range of day, hour, or minute from the last 30 days. Click the calendar icon to select from predefined data ranges, or click inside the text box to define custom values.

Note

The time intervals displayed in the charts adjust based on the length of time you are viewing. Most metrics are averages based on the time interval you are currently viewing.

You can also get the latest metrics by clicking the **Refresh** button.

## View metrics at the node level

By default, the metrics page shows you metrics for all nodes within a cluster (including the driver) averaged over the time period.

You can view metrics for individual nodes by clicking the **All nodes** drop-down menu and selecting the node you want to view metrics for. GPU metrics are only available at the individual-node level. Spark metrics are not available for individual nodes.

To help identify any outlier nodes within the cluster, you can also view metrics for all individual nodes on a single page. To access this view, click the **All nodes** dropdown menu and select **By node**, then select the metric subcategory you want to view.

![Cluster metrics by node for the last 24 hours](<../_media/metrics_by_node_a7a6df_04f34c.png>)

## Download chart data

To export the data for an individual chart, click the overflow menu (**⋯**) in the top-right corner of the chart, then select **Download CSV** or **Download Excel**. The export contains one row per timestamp for each metric displayed on the chart, matching the category, node, and time range currently shown.

Downloads are available for all charts except the **By node** view.

## Hardware metric charts

The following hardware metric charts are available to view in the compute metrics UI:

- **CPU utilization and active nodes**: The line graph displays the number of active nodes at every timestamp for the given compute. The bar graph displays the percentage of time the CPU spent in each mode, based on total CPU seconds cost. The following are the tracked modes:
  - `guest`: If you are running VMs, the CPU those VMs use
  - `iowait`: Time spent waiting for I/O
  - `idle`: Time the CPU had nothing to do
  - `irq`: Time spent on interrupt requests
  - `nice`: Time used by processes that have a positive niceness, meaning a lower priority than other tasks
  - `softirq`: Time spent on software interrupt requests
  - `steal`: If you are a VM, time other VMs “stole” from your CPUs
  - `system`: The time spent in the kernel
  - `user`: The time spent in userland
- **Container memory usage**: The memory consumed by the Spark container, averaged across all applicable nodes. Includes averages of non-reclaimable memory (`Container memory used`), the OS file page cache (`Container memory file cache`), and the configured memory limit (`Container memory limit`).
- **JVM heap usage**: The JVM heap memory usage, averaged across all applicable nodes. Includes averages of the actual heap usage, the heap capacity, and the configured maximum heap limit.
- **Network received and transmitted**: The number of bytes received and transmitted through the network by each device.
- **Free filesystem space**: The total filesystem usage by each mount point, measured in bytes.

## Spark metrics charts

The following Spark metric charts are available to view in the compute metrics UI:

- **Server load distribution**: These tiles show the CPU utilization over the past minute for each node in the compute resource. Each tile is a clickable link to the individual node's metrics page.
- **Active tasks**: The total number of tasks executing at any given time.
- **Total failed tasks**: The total number of tasks that have failed in executors.
- **Total completed tasks**: The total number of tasks that have completed in executors.
- **Total number of tasks**: The total number of all tasks (running, failed, and completed) in executors.
- **Total shuffle read**: The total size of shuffle read data, measured in bytes. `Shuffle read` means the sum of serialized read data on all executors at the beginning of a stage.
- **Total shuffle write:** The total size of shuffle write data, measured in bytes. `Shuffle Write` is the sum of all written serialized data on all executors before transmitting (normally at the end of a stage).
- **Total task duration**: The total elapsed time the JVM spent executing tasks on executors, measured in seconds.

## GPU metric charts

Note

GPU metrics are only available on Databricks Runtime ML 13.3 and above.

The following GPU metric charts are available to view in the compute metrics UI:

- **Server load distribution**: This chart shows the CPU utilization over the past minute for each node.
- **Per-GPU decoder utilization**: The percentage of GPU decoder utilization.
- **Per-GPU encoder utilization**: The percentage of GPU encoder utilization.
- **Per-GPU frame buffer memory utilization bytes**: The frame buffer memory utilization, measured in bytes.
- **Per-GPU memory utilization**: The percentage of GPU memory utilization.
- **Per-GPU utilization**: The percentage of GPU utilization.

## Troubleshooting

If you see incomplete or missing metrics for a period, it could be one of the following issues:

- An outage in the Databricks service responsible for querying and storing metrics.
- Network issues on the customer's side.
- The compute is or was in an unhealthy state.
