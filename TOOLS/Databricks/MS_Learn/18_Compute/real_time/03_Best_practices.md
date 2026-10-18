---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time/03_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time - Best practices

[← Size and scale a Lakehouse//RT warehouse](<02_Size_and_scale_a_Lakehouse_RT_ware.md>) · [Supported features →](<04_Supported_features.md>) · section 3/5 of [Lakehouse Real-Time](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use Lakehouse Real-Time (Lakehouse//RT), a serverless compute type that delivers subsecond SQL read queries on Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get the best results from Lakehouse//RT, prepare your workloads before you move them over:

- **Validate on serverless SQL first.** Run your queries on a serverless SQL warehouse and confirm that they run in a few seconds.
- **Use Unity Catalog managed tables.** Managed tables with [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>) and [liquid clustering](<../../21_Tables/clustering/_index.md>) ensure that your data is well clustered for your workload patterns.
- **Verify queries are selective.** For sub-second latency, verify that your queries scan lesser amounts of data. Filter early with `WHERE` clauses, select only the columns you require, and lean on aggregations. Joining across tables is supported, but if you find your query getting complex or slow, consider using materialized views that pre-aggregate your data for faster latencies.
- **Check SQL coverage.** Lakehouse//RT supports ANSI-compliant read queries only. Confirm that your workloads are [ANSI compliant](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance#sql-functions) and avoid the unsupported statements, functions, and data types listed under [Limitations](#limitations).
