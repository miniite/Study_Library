---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/07_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Use predictive optimization

[← 3. Design workloads for performance - Prefer larger clusters](<06_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Use Unity Catalog managed tables →](<08_3_Design_workloads_for_performance.md>) · section 7/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To improve performance, tables require regular maintenance, such as optimizing the layout of the data, cleaning up old versions of data files that are no longer needed, and updating the clustering of the data. To ensure optimal performance, some of these tasks require a good understanding of data access patterns across the platform.

Databricks Unity Catalog governs all reads and writes for the tables it manages and is aware of all query patterns across the platform. Based on these patterns, [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>) can optimize tables according to how the data is actually being used, typically resulting in significant performance improvements. In addition, predictive optimization eliminates the need to manually manage maintenance operations for Delta tables on Databricks. The platform automatically identifies tables that would benefit from maintenance operations and runs them for the user.

Databricks recommends you [enable predictive optimization](<../../21_Tables/predictive_optimization/02_Enable_predictive_optimization.md#enable-predictive-optimization>) for your account, catalog, or schema, if it isn't enabled already (as with [managed tables](#use-unity-catalog-managed-tables)).
