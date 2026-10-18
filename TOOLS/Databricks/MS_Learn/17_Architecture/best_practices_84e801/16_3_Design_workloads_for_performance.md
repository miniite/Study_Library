---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/16_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Optimize join performance

[← 3. Design workloads for performance - Avoid over-partitioning](<15_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Run analyze table to collect table statistics →](<17_3_Design_workloads_for_performance.md>) · section 16/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Consider **range join optimization**.

  A range join occurs when two relations are joined using a point in an interval or an interval overlap condition. The [range join optimization](<../../21_Tables/range_join/_index.md>) support in Databricks Runtime can bring orders of magnitude improvement in query performance but requires careful manual tuning.
- Use **adaptive query execution**.

  [Adaptive query execution](<../../21_Tables/aqe/_index.md>) (AQE) is query re-optimization that occurs during query execution. It has 4 major features:

  - Dynamically changes sort merge join into broadcast hash join.
  - Dynamically coalesces partitions after shuffle exchange.
  - Dynamically handles skew in sort merge join and shuffle hash join.
  - Dynamically detects and propagates empty relations.

  It is recommended to keep AQE enabled. Different features can be [configured separately](<../../21_Tables/aqe/04_Configuration.md#configuration>).

For more details, see the [Comprehensive guide to optimize Databricks, Spark and Delta Lake workloads](https://www.databricks.com/discover/pages/optimize-data-workloads-guide).
