---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_3c14af/03_3_Design_for_autoscaling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliability - 3. Design for autoscaling

[← 2. Manage data quality](<02_2_Manage_data_quality.md>) · [4. Test recovery procedures →](<04_4_Test_recovery_procedures.md>) · section 3/4 of [Best practices for reliability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Best practices for reliability on Azure Databricks: design for failure, use ACID Delta Lake storage, autoscale workloads, automate recovery, and test resilience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Enable autoscaling for ETL workloads

[Autoscaling](<../../18_Compute/configure/_index.md>) allows clusters to automatically resize based on workloads. Autoscaling can benefit many use cases and scenarios from both a cost and performance perspective. The documentation provides considerations for determining whether to use autoscaling and how to get the most benefit.

For streaming workloads, Databricks recommends using Lakeflow pipelines with autoscaling. [Databricks enhanced autoscaling](<../../07_Data_Engineering/auto_scaling.md>) optimizes cluster utilization by automatically allocating cluster resources based on workload volume, with minimal impact on the data processing latency of your pipelines.

### Enable autoscaling for SQL warehouse

The scaling parameter of a SQL warehouse sets the minimum and the maximum number of clusters over which queries sent to the warehouse are distributed. The default is one one cluster without autoscaling.

To handle more concurrent users for a given warehouse, increase the number of clusters. To learn how Azure Databricks adds clusters to and removes clusters from a warehouse, see [SQL warehouse sizing, scaling, and queuing behavior](<../../18_Compute/warehouse_behavior.md>).
