---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/09_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Use native Spark operations

[← 3. Design workloads for performance - Use Unity Catalog managed tables](<08_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Use native platform engines →](<10_3_Design_workloads_for_performance.md>) · section 9/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

User-defined functions (UDFs) are a great way to extend the functionality of Spark SQL. However, don't use Python or Scala UDFs if a native function exists:

- [Spark SQL](https://spark.apache.org/docs/latest/api/sql/index.html)
- [PySpark](https://spark.apache.org/docs/latest/api/python/tutorial/pandas_on_spark/index.html)

Reasons:

- Serialization is required to transfer data between Python and Spark. This significantly slows down queries.
- Increased effort to implement and test functionality that already exists in the platform.

If native functions are missing and should be implemented as Python UDFs, use [Pandas UDFs](<../../23_Developers/pandas/_index.md>). [Apache Arrow](https://arrow.apache.org/) ensures data moves efficiently back and forth between Spark and Python.
