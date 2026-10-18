---
id: "TOOLS/Databricks/MS_Learn/21_Tables/change_data_feed/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use change data feed on Azure Databricks - Limitations

[← Legacy change data feed for Delta Lake](<02_Legacy_change_data_feed_for_Delta.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use change data feed on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use automatic and legacy change data feed to track row-level changes for Delta Lake and Apache Iceberg v3 tables on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed](https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following limitations for change data feeds:

### Tables with column mapping

With column mapping enabled on a Delta Lake table, you can drop or rename columns without rewriting data files. See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).

However, change data feeds have limitations after non-additive schema changes. Non-additive schema changes include the following operations:

- Rename or drop columns.
- Alter column data types.
- Alter column nullability, such as with `ALTER COLUMN ... SET NOT NULL`. See [`NOT NULL` constraint](<../constraints.md#not-null-constraint>).

You can't read change data feeds for a transaction or range in which a non-additive schema change occurs.

To allow for non-additive schema changes before or after the specified range of batch reads, queries use the schema of the range's end version rather than the latest table version. Queries still fail if the version range spans a non-additive schema change.

### Automatic change data feed

- Because change data feed isn't supported in the Apache Iceberg spec, external Iceberg clients can't query automatic change data feed. See the [Iceberg table spec](https://iceberg.apache.org/spec/).
- For multi-statement transactions, if the source table was modified during the transaction, automatic change data feed isn't supported.
- Automatic change data feed isn't supported on tables with row filters or column masks. See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).
- Change data feed queries can't span table versions where a non-additive schema change occurred, such as a column rename, drop, or data type change. Split the query into ranges before and after the schema change.
