---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/15_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Avoid over-partitioning

[← 3. Design workloads for performance - Use data skipping](<14_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Optimize join performance →](<16_3_Design_workloads_for_performance.md>) · section 15/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the past, [partitioning](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-partition) was the most common way to skip data. However, partitioning is static and manifests itself as a filesystem hierarchy. There is no easy way to change partitions as access patterns change over time. Often, partitioning leads to over-partitioning - in other words, too many partitions with too small files, resulting in poor query performance.

Databricks recommends that you do not partition tables below 1TB in size, and that you only partition by a column if you expect the data in each partition to be at least 1GB.

Databricks recommends that you use [liquid clustering](<../../21_Tables/clustering/_index.md>) instead of partitioning for new Delta tables.
