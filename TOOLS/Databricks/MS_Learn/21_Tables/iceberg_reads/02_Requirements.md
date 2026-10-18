---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Requirements

[← How Iceberg reads work](<01_How_Iceberg_reads_work.md>) · [Enable Iceberg reads →](<03_Enable_Iceberg_reads.md>) · section 2/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable Iceberg reads, the following requirements must be met:

- The Delta Lake table must be registered to Unity Catalog. Both managed and external tables are supported.
- The table must have column mapping enabled. See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).
  - After `IcebergCompatV2` is enabled for a table, you can't drop the `columnMapping` table feature.
- The Delta Lake table must have a `minReaderVersion` >= 2 and `minWriterVersion` >= 7. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).
- Writes to the table must use Databricks Runtime 14.3 LTS or above.

Note

You cannot enable deletion vectors on a table with Iceberg reads enabled.

Use `REORG` to turn off and purge deletion vectors while enabling Iceberg reads on an existing table with deletion vectors enabled. See [Enable or upgrade Iceberg read support using `REORG`](#reorg).
