---
id: "TOOLS/Databricks/MS_Learn/21_Tables/variant"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/variant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Variant type support for Apache Iceberg and Delta Lake

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/features/variant)

<!-- explainer:start -->
> **From Microsoft Learn** - The VARIANT data type on Azure Databricks allows Delta Lake tables to store semi-structured data alongside structured columns. Apache Iceberg v3 tables include VARIANT support by default.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/variant](https://learn.microsoft.com/en-us/azure/databricks/tables/features/variant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `VARIANT` data type stores semi-structured data. For examples on working with `VARIANT`, see [Query variant data](<../06_Data_guides/variant/_index.md>).

All Apache Iceberg v3 tables include `VARIANT` type support. See [Use Apache Iceberg v3 features](<iceberg_v3.md>). For Delta Lake tables, you must explicitly enable `VARIANT` type support.

You must use Databricks Runtime 15.4 LTS or above to read and write tables with variant support enabled.

## Enable variant on a table

To enable variant, create a new table with a `VARIANT` type column:

```sql
CREATE TABLE table_name (variant_column VARIANT)
```

To enable support for `VARIANT` on an existing table, use the following syntax:

```sql
ALTER TABLE table_name SET TBLPROPERTIES('delta.feature.variantType' = 'supported')
```

Note

Enabling variant upgrades the table writer protocol. This might affect compatibility with external Delta Lake clients. See [Delta Lake feature compatibility and protocols](<feature_compatibility/_index.md>).

## Limitations

Support for the `VARIANT` data type has the following limitations:

- You can't use variant columns to partition a table.
- A variant column can't be a clustering key for a table.
- You can't use variant columns with `GROUP BY` or `ORDER BY` clauses.
- You can't call `DISTINCT` on a variant column.
- You can't use SQL set operators (`INTERSECT`, `UNION`, `EXCEPT`) with variant columns.
- You can't use column generation to create a variant column.
- Variant columns don't support `minValues` or `maxValues` statistics.
- A variant column can't contain a value larger than 128 MiB (16 MiB in Databricks Runtime 17.1 and below).
