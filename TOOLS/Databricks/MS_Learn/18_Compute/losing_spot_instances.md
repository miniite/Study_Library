---
id: "TOOLS/Databricks/MS_Learn/18_Compute/losing_spot_instances"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/losing-spot-instances"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Losing spot instances

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/losing-spot-instances)

<!-- explainer:start -->
> **From Microsoft Learn** - Reduce Spark job slowdowns and failures from reclaimed spot or preemptible instances by changing instance types or running critical work on on-demand instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/losing-spot-instances](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/losing-spot-instances); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the cloud provider reclaims spot instances, the executors on those instances terminate and all their active tasks fail. Spark must rerun those tasks, which slows the job and might cause stage or job failures.

Use this page when the compute's **Event log** shows that spot instances were lost or reclaimed. If the event log shows that the compute resized because of autoscaling, removed executors are expected and not an error. If the event log doesn't explain the lost executors, see [Failing jobs or executors removed](<failing_spark_jobs.md>).

## Reduce spot instance losses

Frequent spot instance losses might mean that the instance type has a high reclaim rate. To reduce losses, try these approaches:

- **Choose instance types with lower eviction rates.** To see how often each instance type is evicted, see the pricing and eviction history section of [Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms).
- **Stop using spot instances.** Clear the **Spot instances** checkbox in the compute configuration. See  [Spot instances](<configure/08_Performance_settings_Advanced_perf.md#spot-instances>).

When spot instances are evicted, Azure Databricks attempts to acquire new spot instances and falls back to on-demand instances if spot instances aren't available.

## Use on-demand instances for the driver and latency-sensitive workloads

If the cloud provider reclaims the driver, the job fails immediately. Databricks recommends using an on-demand instance for the driver node so that the cloud provider can't reclaim it. If you use a spot instance pool for workers, select an on-demand pool as the **Driver type**. See [Pool best practices](<pool_best_practices.md>).

An on-demand driver doesn't protect the workers. When the cloud provider reclaims a worker, its executors terminate and their active tasks fail. The job continues, but Spark must rerun those tasks, which slows the job and might cause stage or job failures. Use spot instances only for workloads that can tolerate delays. See [Classic compute configuration best practices](<cluster_config_best_practices/_index.md>).
