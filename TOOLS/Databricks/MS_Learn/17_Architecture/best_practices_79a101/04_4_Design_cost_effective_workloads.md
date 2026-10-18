---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_79a101/04_4_Design_cost_effective_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for cost optimization - 4. Design cost-effective workloads

[← 3. Monitor and control cost](<03_3_Monitor_and_control_cost.md>) · [overview ↑](<_index.md>) · section 4/4 of [Best practices for cost optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Best practices for cost optimization on Azure Databricks: choose optimal resources, dynamically allocate and scale compute, monitor spend, and design cost-effective workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Balance always-on and triggered streaming

Traditionally, when people think about streaming, terms such as “real-time”, “24/7,” or “always on” come to mind. If data ingestion happens in real-time, the underlying compute resources must run 24/7, incurring costs every single hour of the day.

However, not every use case that relies on a continuous stream of events requires those events to be immediately added to the analytics data set. If the business requirement for the use case only requires fresh data every few hours or every day, then that requirement can be met with only a few runs per day, resulting in a significant reduction in workload cost. Databricks recommends using Structured Streaming with the `AvailableNow` trigger for incremental workloads that do not have low latency requirements. See [`AvailableNow`: Incremental batch processing](<../../22_Apache_Spark/triggers.md#available-now>).

### Balance between on-demand and capacity excess instances

[Spot instances](<../../18_Compute/cluster_config_best_practices/_index.md>) take advantage of excess virtual machine resources in the cloud that are available at a lower price. To save costs, Azure Databricks supports creating clusters using spot instances. Databricks recommends that the first instance (the Spark driver) should always be an on-demand virtual machine. Spot instances are a good choice for workloads where it is acceptable to take longer because one or more spot instances have been evicted by the cloud provider.
