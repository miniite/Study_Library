---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency

**Learn page, split into 19 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These best practices help you scale resources and tune workloads for cost-effective throughput on Azure Databricks, organized by the architectural principles in the following sections.

## Sections (read in order)

1. [1. Vertical scaling, horizontal scaling, and linear scalability](<01_1_Vertical_scaling_horizontal_scal.md>)
2. [2. Use serverless architectures](<02_2_Use_serverless_architectures.md>)
3. [3. Design workloads for performance - Understand your data ingestion and access patterns](<03_3_Design_workloads_for_performance.md>)
4. [3. Design workloads for performance - Use parallel computation where it is beneficial](<04_3_Design_workloads_for_performance.md>)
5. [3. Design workloads for performance - Analyze the whole chain of execution](<05_3_Design_workloads_for_performance.md>)
6. [3. Design workloads for performance - Prefer larger clusters](<06_3_Design_workloads_for_performance.md>)
7. [3. Design workloads for performance - Use predictive optimization](<07_3_Design_workloads_for_performance.md>)
8. [3. Design workloads for performance - Use Unity Catalog managed tables](<08_3_Design_workloads_for_performance.md>)
9. [3. Design workloads for performance - Use native Spark operations](<09_3_Design_workloads_for_performance.md>)
10. [3. Design workloads for performance - Use native platform engines](<10_3_Design_workloads_for_performance.md>)
11. [3. Design workloads for performance - Understand your hardware and workload type](<11_3_Design_workloads_for_performance.md>)
12. [3. Design workloads for performance - Use caching](<12_3_Design_workloads_for_performance.md>)
13. [3. Design workloads for performance - Use compaction](<13_3_Design_workloads_for_performance.md>)
14. [3. Design workloads for performance - Use data skipping](<14_3_Design_workloads_for_performance.md>)
15. [3. Design workloads for performance - Avoid over-partitioning](<15_3_Design_workloads_for_performance.md>)
16. [3. Design workloads for performance - Optimize join performance](<16_3_Design_workloads_for_performance.md>)
17. [3. Design workloads for performance - Run analyze table to collect table statistics](<17_3_Design_workloads_for_performance.md>)
18. [4. Run performance testing in the scope of development](<18_4_Run_performance_testing_in_the_s.md>)
19. [5. Monitor performance](<19_5_Monitor_performance.md>)
