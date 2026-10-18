---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/14_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Use data skipping

[← 3. Design workloads for performance - Use compaction](<13_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Avoid over-partitioning →](<15_3_Design_workloads_for_performance.md>) · section 14/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data skipping can significantly improve query performance by skipping over data that doesn't meet the query criteria. This reduces the amount of data that needs to be read and processed, leading to faster query execution times.

To achieve this, data skipping information is automatically collected when you write data to a Delta table (by default Delta Lake on Azure Databricks collects statistics on the first 32 columns defined in your table schema). Delta Lake on Azure Databricks uses this information (minimum and maximum values) at query time to provide faster queries. See [Data skipping](<../../21_Tables/data_skipping.md>).

Databricks recommends that you use [liquid clustering](<../../21_Tables/clustering/_index.md>) for data skipping. Liquid clustering simplifies data layout decisions and optimizes query performance. It also allows you to redefine clustering keys without rewriting existing data, and allows data layouts to evolve with analytical needs over time.

Tables with the following characteristics benefit from liquid clustering:

- Filtered by columns with high cardinality.
- With significantly skewed data distribution.
- That grow rapidly and require maintenance and tuning effort.
- With concurrent write requests.
- With access patterns that change over time.
- Where a typical partition key could leave the table with too many or too few partitions.

For more details and techniques see the [Comprehensive Guide to Optimize Databricks, Spark, and Delta Lake Workloads](https://www.databricks.com/discover/pages/optimize-data-workloads-guide).
