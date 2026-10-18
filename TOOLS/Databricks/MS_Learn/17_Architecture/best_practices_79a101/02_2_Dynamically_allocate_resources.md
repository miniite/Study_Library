---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_79a101/02_2_Dynamically_allocate_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for cost optimization - 2. Dynamically allocate resources

[← 1. Choose optimal resources](<01_1_Choose_optimal_resources.md>) · [3. Monitor and control cost →](<03_3_Monitor_and_control_cost.md>) · section 2/4 of [Best practices for cost optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Best practices for cost optimization on Azure Databricks: choose optimal resources, dynamically allocate and scale compute, monitor spend, and design cost-effective workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use auto-scaling compute

With [autoscaling](<../../18_Compute/configure/_index.md>), Databricks dynamically reallocates workers to account for the characteristics of your job. Certain parts of your pipeline may be more computationally intensive than others, and Databricks automatically adds additional workers during those phases of your job (and removes them when they're no longer needed). Autoscaling can reduce overall costs compared to a statically sized compute instance.

Compute auto-scaling has limitations when scaling down cluster size for structured streaming workloads. Databricks recommends using [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) with [enhanced autoscaling](<../../07_Data_Engineering/auto_scaling.md>) for streaming workloads.

### Use auto termination

Azure Databricks provides several features to help control costs by reducing idle resources and controlling when compute resources can be deployed.

- Configure auto termination for all interactive compute resources. After a specified idle time, the compute resource shuts down. See [Automatic termination](<../../18_Compute/configure/08_Performance_settings_Advanced_perf.md#automatic-termination>).
- For use cases where compute is needed only during business hours, compute resources can be configured with auto termination, and a scheduled process can restart compute (and possibly prewarm data if necessary) in the morning before users are back at their desktops. See [CACHE SELECT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-cache).
- If compute startup times are too long, consider using cluster pools, see [Pool best practices](<../../18_Compute/pool_best_practices.md>). Azure Databricks pools are a set of idle, ready-to-use instances. When cluster nodes are created using the idle instances, cluster start and auto-scaling times are reduced. If the pools have no idle instances, the pools expand by allocating a new instance from the instance provider in order to accommodate the cluster's request.

Azure Databricks does not charge [Databricks Units](<../../02_What_is_Databricks/concepts/01_Accounts_and_workspaces.md#billing-databricks-units-dbus>) (DBUs) while instances are idle in the pool, resulting in cost savings. Instance provider billing does apply.

### Use compute policies to control costs

Compute policies can enforce many cost-specific restrictions for compute resources. See [Operational Excellence - Use compute policies](<../best_practices_32ca30/02_2_Automate_deployments_and_workloa.md#standardize-compute-configurations>). For example:

- Enable [cluster autoscaling](<../best_practices_3c14af/03_3_Design_for_autoscaling.md#3-design-for-autoscaling>) with a set minimum number of worker nodes.
- Enable [cluster auto termination](#use-auto-termination) with a reasonable value (for example, 1 hour) to avoid paying for idle times.
- Ensure that only cost-efficient VM instances can be selected. Follow the best practices for cluster configuration. See [Classic compute configuration best practices](<../../18_Compute/cluster_config_best_practices/_index.md>).
- Apply a [spot instance strategy](#balance-between-on-demand-and-capacity-excess-instances).
