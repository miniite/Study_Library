---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/08_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Use Unity Catalog managed tables

[← 3. Design workloads for performance - Use predictive optimization](<07_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Use native Spark operations →](<09_3_Design_workloads_for_performance.md>) · section 8/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables in Unity Catalog can be created as [managed tables](<../../21_Tables/managed/_index.md>) or [external tables](<../../21_Tables/external.md>). To create external tables you must specify the object storage location, and you are responsible for maintaining and optimizing these tables. For managed tables, Databricks manages the entire data lifecycle, including file layout and the automatically enabled [predictive optimization](#use-predictive-optimization), which typically results in significant performance improvements.

It is recommended to use [Unity Catalog managed tables](<../../21_Tables/managed/_index.md>) for all tabular data managed in Databricks.
