---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/01_Supported_type_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Supported type changes

[← overview](<_index.md>) · [Widen types with automatic schema evolution →](<02_Widen_types_with_automatic_schema.md>) · section 1/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can widen types according to the following rules:

| Source type | Supported wider types |
| --- | --- |
| `BYTE` | `SHORT`, `INT`, `BIGINT`, `DECIMAL`, `DOUBLE` |
| `SHORT` | `INT`, `BIGINT`, `DECIMAL`, `DOUBLE` |
| `INT` | `BIGINT`, `DECIMAL`, `DOUBLE` |
| `BIGINT` | `DECIMAL` |
| `FLOAT` | `DOUBLE` |
| `DECIMAL` | `DECIMAL` with greater precision and scale |
| `DATE` | `TIMESTAMP_NTZ` |
| `VOID` | Any type |

Type changes are supported for top-level columns and fields nested inside structs, maps, and arrays.

Note

`VOID` to any type does not require type widening to be enabled on the table. Any operation that updates the type of a `VOID` column succeeds without additional configuration. `VOID` type widening is available in Databricks Runtime 18.2 and above.

### Decimal behavior

Spark truncates the fractional part of a value by default when an operation promotes an integer type to a `decimal` or `double` and a downstream ingestion writes the value back to an integer column. For details about assignment policy behavior, see [Store assignment](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance#store-assignment).

When changing any numeric type to `decimal`, the total precision must be equal to or greater than the starting precision. If you also increase the scale, the total precision must increase by a corresponding amount.

The minimum target for `byte`, `short`, and `int` types is `decimal(10,0)`. The minimum target for `long` is `decimal(20,0)`.

If you want to add two decimal places to a field with `decimal(10,1)`, the minimum target is `decimal(12,3)`.

## Enable type widening

Note

Enabling type widening upgrades the reader and writer protocols. This might affect compatibility with external Delta Lake clients. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

You can enable type widening on an existing table by setting the `delta.enableTypeWidening` table property to `true`:

```sql
  ALTER TABLE <table_name> SET TBLPROPERTIES ('delta.enableTypeWidening' = 'true')
```

You can also enable type widening during table creation:

```sql
  CREATE TABLE T(c1 INT) TBLPROPERTIES('delta.enableTypeWidening' = 'true')
```

## Manually apply a type change

Use the `ALTER COLUMN` command to manually change types:

```sql
ALTER TABLE <table_name> ALTER COLUMN <col_name> TYPE <new_type>
```

This operation updates the table schema without rewriting the underlying data files. See [ALTER TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column#alter-column-clause) for more details.
