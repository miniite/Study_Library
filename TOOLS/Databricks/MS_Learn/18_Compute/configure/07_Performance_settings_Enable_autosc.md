---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/07_Performance_settings_Enable_autosc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Performance settings - Enable autoscaling

[← Performance settings - Single-node compute](<06_Performance_settings_Single_node_c.md>) · [Performance settings - Advanced performance settings →](<08_Performance_settings_Advanced_perf.md>) · section 7/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When **Enable autoscaling** is checked, you can provide a minimum and maximum number of workers for the compute resource. Databricks then chooses the appropriate number of workers required to run your job.

To set the minimum and the maximum number of workers your compute resource will autoscale between, use the **Min** and **Max** fields next to the **Worker type** dropdown.

If you don't enable autoscaling, you must enter a fixed number of workers in the **Workers** field next to the **Worker type** dropdown.

Note

When the compute resource is running, the compute details page displays the number of allocated workers. You can compare number of allocated workers with the worker configuration and make adjustments as needed.

#### Benefits of autoscaling

With autoscaling, Azure Databricks dynamically reallocates workers to account for the characteristics of your job. Certain parts of your pipeline may be more computationally demanding than others, and Databricks automatically adds additional workers during these phases of your job (and removes them when they're no longer needed).

Autoscaling makes it easier to achieve high utilization because you don't need to provision the compute to match a workload. This applies especially to workloads whose requirements change over time (like exploring a dataset during the course of a day), but it can also apply to a one-time shorter workload whose provisioning requirements are unknown. Autoscaling thus offers two advantages:

- Workloads can run faster compared to a constant-sized under-provisioned compute resource.
- Autoscaling can reduce overall costs compared to a statically-sized compute resource.

Depending on the constant size of the compute resource and the workload, autoscaling gives you one or both of these benefits at the same time. The compute size can go below the minimum number of workers selected when the cloud provider terminates instances. In this case, Azure Databricks continuously retries to re-provision instances in order to maintain the minimum number of workers.

Note

Autoscaling is not available for `spark-submit` jobs.

Note

Compute auto-scaling has limitations scaling down cluster size for Structured Streaming workloads. Databricks recommends using Spark Declarative Pipelines on Lakeflow with enhanced autoscaling for streaming workloads. See [Optimize Lakeflow pipeline cluster utilization with autoscaling](<../../07_Data_Engineering/auto_scaling.md>).

#### How autoscaling behaves

Workspace on the Premium plan use optimized autoscaling. Workspaces on the standard pricing plan use standard autoscaling.

Optimized autoscaling has the following characteristics:

- Scales up from min to max in at most 2 scaling events.
- Can scale down, even if the compute resource is not idle, by looking at the shuffle file state.
- Scales down based on a percentage of current nodes.
- On job compute, scales down if the compute resource is underutilized over the last 40 seconds.
- On all-purpose compute, scales down if the compute resource is underutilized over the last 150 seconds.
- The `spark.databricks.aggressiveWindowDownS` Spark configuration property specifies in seconds how often the compute makes down-scaling decisions. Increasing the value causes the compute to scale down more slowly. The maximum value is 600.

Standard autoscaling is used in standard plan workspaces. Standard autoscaling has the following characteristics:

- Starts by adding 8 nodes. Then scales up exponentially, taking as many steps as required to reach the max.
- Scales down when 90% of the nodes are not busy for 10 minutes and the compute has been idle for at least 30 seconds.
- Scales down exponentially, starting with 1 node.

Warning

Do not enable Apache Spark Dynamic Allocation (`spark.dynamicAllocation.enabled`) on compute resources that use Databricks autoscaling. Databricks autoscaling manages worker nodes and executor lifecycle at the platform level. Enabling Spark Dynamic Allocation in parallel can cause conflicting scaling decisions, leading to executor churn, `NODES_LOST` errors, and tasks that are never picked up.

#### Autoscaling with pools

If you are attaching your compute resource to a pool, consider the following:

- Make sure the compute size requested is less than or equal to the [minimum number of idle instances](<../pools.md#pool-min>) in the pool. If it is larger, compute startup time will be equivalent to compute that doesn't use a pool.

- Make sure the maximum compute size is less than or equal to the [maximum capacity](<../pools.md#pool-max>) of the pool. If it is larger, the compute creation will fail.

#### Autoscaling example

If you reconfigure a static compute resource to autoscale, Azure Databricks immediately resizes the compute resource within the minimum and maximum bounds and then starts autoscaling. As an example, the following table demonstrates what happens to a compute resource with a certain initial size if you reconfigure the compute resource to autoscale between 5 and 10 nodes.

| Initial size | Size after reconfiguration |
| --- | --- |
| 6 | 6 |
| 12 | 10 |
| 3 | 5 |
