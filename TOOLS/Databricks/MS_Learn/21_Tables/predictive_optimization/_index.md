---
id: "TOOLS/Databricks/MS_Learn/21_Tables/predictive_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Predictive optimization for Unity Catalog managed tables

**Learn page, split into 3 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization)

<!-- explainer:start -->
> **From Microsoft Learn** - Predictive optimization automatically runs `OPTIMIZE`, `VACUUM`, and `ANALYZE` on Unity Catalog managed Delta Lake and Apache Iceberg tables on Azure Databricks, eliminating manual maintenance and reducing storage costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Predictive optimization automatically runs `OPTIMIZE`, `VACUUM`, and `ANALYZE` on Unity Catalog managed tables (Delta Lake and Iceberg) on Azure Databricks, eliminating manual maintenance and time spent tracking performance issues.

Note

Predictive optimization is enabled by default for accounts created on or after November 11, 2024. Databricks is enabling existing accounts with a gradual rollout. This rollout is expected to complete by August 2026. To check whether your account is already enabled, see [Verify whether predictive optimization is enabled](#check-po-enabled).

With predictive optimization enabled, Databricks automatically does the following:

- Identifies tables that would benefit from maintenance operations and queues those operations to run.
- Collects statistics when data is written to a managed table.

This eliminates unnecessary maintenance runs and the burden of tracking and troubleshooting performance manually.

Databricks recommends predictive optimization for all Unity Catalog managed tables. For example, automatic liquid clustering uses intelligent optimization of data layout based on your data usage patterns. See [Use liquid clustering for tables](<../clustering/_index.md>).

## Sections (read in order)

1. [What operations does predictive optimization run?](<01_What_operations_does_predictive_op.md>)
2. [Enable predictive optimization](<02_Enable_predictive_optimization.md>)
3. [Check why predictive optimization skipped a table](<03_Check_why_predictive_optimization.md>)
