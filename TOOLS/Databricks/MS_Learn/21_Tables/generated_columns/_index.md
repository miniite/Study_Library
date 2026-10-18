---
id: "TOOLS/Databricks/MS_Learn/21_Tables/generated_columns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake generated columns

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns)

<!-- explainer:start -->
> **From Microsoft Learn** - Delta Lake generated columns on Azure Databricks automatically compute and store column values from user-defined expressions, enabling derived partitions and reducing write complexity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns](https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Delta Lake generated columns automatically compute and store values from a user-defined expression over other columns in the table. When you write to a table without providing values for generated columns, Delta Lake computes them automatically. If you do provide values, they must satisfy `(<value> <=> <generation expression>) IS TRUE` or the write fails. See [Constraints on Azure Databricks](<../constraints.md>).

For example, you can compute a `price_with_tax` column from `base_price * 1.1` without requiring writes to specify data for `price_with_tax`.

Like regular columns, generated columns are physically stored in the table's underlying data files.

Note

Enabling generated columns upgrades the table writer protocol. This might affect compatibility with external Delta Lake clients. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

## Sections (read in order)

1. [Create a table with generated columns](<01_Create_a_table_with_generated_colu.md>)
2. [Partition filter generation](<02_Partition_filter_generation.md>)
3. [Identity columns](<03_Identity_columns.md>)
4. [Generated columns and column masks](<04_Generated_columns_and_column_masks.md>)
