---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/01_Design_cluster_sizing_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Design cluster sizing strategy

[← overview](<_index.md>) · [Design SQL warehouse sizing strategy →](<02_Design_SQL_warehouse_sizing_strate.md>) · section 1/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For classic compute workloads, follow cluster sizing best practices to find a reasonable starting point for your workloads.

**Cluster sizing considerations**

- **Workload type**: Batch processing requires larger clusters. Interactive workloads benefit from autoscaling.
- **Data volume**: Size clusters based on expected data volume and parallelism requirements.
- **Performance requirements**: Balance between cost and query latency.
- **Autoscaling**: Enable autoscaling for workloads with variable demand.
- **Instance types**: Choose instance types based on CPU, memory, and I/O requirements.

**Cluster sizing patterns**

- **Small clusters** (2-8 nodes): Development, testing, and small datasets.
- **Medium clusters** (8-32 nodes): Production ETL and analytics workloads.
- **Large clusters** (32+ nodes): Large-scale batch processing and machine learning training.

**Best practices for cluster sizing**

- Start with a baseline configuration and iterate based on performance metrics.
- Use autoscaling to handle variable workloads efficiently.
- Monitor cluster utilization metrics (for example, CPU, memory, I/O) to right-size clusters.
- Use spot/preemptible instances for fault-tolerant workloads to reduce cost.
- Document cluster sizing decisions and performance baselines.

For detailed cluster sizing guidance, see [Classic compute configuration best practices](<../../18_Compute/cluster_config_best_practices/_index.md>).
