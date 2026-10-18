---
id: "TOOLS/Databricks/MS_Learn/21_Tables/predictive_optimization/01_What_operations_does_predictive_op"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Predictive optimization for Unity Catalog managed tables - What operations does predictive optimization run?

[← overview](<_index.md>) · [Enable predictive optimization →](<02_Enable_predictive_optimization.md>) · section 1/3 of [Predictive optimization for Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Predictive optimization automatically runs `OPTIMIZE`, `VACUUM`, and `ANALYZE` on Unity Catalog managed Delta Lake and Apache Iceberg tables on Azure Databricks, eliminating manual maintenance and reducing storage costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Predictive optimization runs the following operations on Unity Catalog managed tables:

| Operation | Description |
| --- | --- |
| `OPTIMIZE` | Triggers incremental clustering for enabled tables. See [Use liquid clustering for tables](<../clustering/_index.md>). Improves query performance by optimizing file sizes. See [Optimize data file layout](<../optimize.md>). |
| `VACUUM` | Reduces storage costs by deleting data files no longer referenced by the table. On tables with Iceberg reads enabled, also cleans up Iceberg metadata for older table versions. See [Remove unused data files with vacuum](<../vacuum/_index.md>) and [VACUUM and Iceberg metadata cleanup](<../iceberg_reads/_index.md>). |
| `ANALYZE` | Scans the table and collects statistics to improve query performance. See [ANALYZE TABLE … COMPUTE STATISTICS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-analyze-compute-statistics). To remove statistics collected by predictive optimization, see [ANALYZE TABLE … DROP STATISTICS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-analyze-drop-statistics). |

Note

`OPTIMIZE` does not run `ZORDER` when executed by predictive optimization. On tables that use Z-order, predictive optimization ignores Z-ordered files.

If automatic liquid clustering is enabled, predictive optimization might select new clustering keys before clustering data. See [Automatic liquid clustering](<../clustering/_index.md>).

Warning

The retention window for `VACUUM` is determined by the `delta.deletedFileRetentionDuration` table property, which defaults to 7 days. `VACUUM` removes data files no longer referenced by a Delta table version within that window. To retain data for longer durations (for example, to support extended time travel), set this property before you enable predictive optimization:

```sql
ALTER TABLE table_name SET TBLPROPERTIES ('delta.deletedFileRetentionDuration' = '30 days');
```

If you set `delta.deletedFileRetentionDuration` to less than 7 days, predictive optimization still retains data files for a minimum of 7 days when it runs `VACUUM FULL`. This 7-day minimum prevents data loss and preserves recent time travel for the table.

## Compute and billing

Predictive optimization runs `ANALYZE`, `OPTIMIZE`, and `VACUUM` operations using serverless compute for jobs. Your account is billed for this compute using a serverless jobs SKU.

See pricing for [Databricks managed services](https://www.databricks.com/product/pricing/managed-services). See [Track predictive optimization with system tables](#observability).

## Prerequisites

The following requirements must be met to use predictive optimization:

- Your Azure Databricks workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons) in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).
- You must use SQL warehouses or Databricks Runtime 12.2 LTS or above.
- Only Unity Catalog managed tables are supported.

- If you require private connectivity for your storage accounts, configure serverless private connectivity. See [Configure private connectivity to Azure resources](<../../26_Security_compliance/serverless_private_link/_index.md>).
