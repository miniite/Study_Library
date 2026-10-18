---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/09_Arguments_WITH_schema"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Arguments - WITH schema

[← Arguments - Content options](<08_Arguments_Content_options.md>) · [Permissions →](<10_Permissions.md>) · section 9/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `WITH` schema specifies the columns that define the result set of the `OPENROWSET` function. It includes column definitions for every column that `OPENROWSET` returns and outlines the mapping rules that bind the underlying file columns to the columns in the result set.

In the following example:

- The `country_region` column has **varchar(50)** type and references the underlying column with the same name.
- The `date` column references a CSV or Parquet column or JSONL property with a different physical name.
- The `cases` column references the third column in the file.
- The `fatal_cases` column references a nested Parquet property or JSONL sub-object.

```sql
SELECT *
FROM OPENROWSET(<...>) 
WITH (
        country_region varchar(50), --> country_region column has varchar(50) type and referencing the underlying column with the same name
        [date] DATE '$.updated',   --> date is referencing a CSV/Parquet column or JSONL property with a different physical name
        cases INT 3,             --> cases is referencing third column in the file
        fatal_cases INT '$.statistics.deaths'  --> fatal_cases is referencing a nested Parquet property or JSONL sub-object
     );
```

#### <column_name>

The name of the column that `OPENROWSET` returns in the result rowset. `OPENROWSET` reads data for this column from the underlying file column with the same name, unless you override it by using `<column_path>` or `<column_ordinal>`. The column name must follow the [rules for column name identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers#rules-for-regular-identifiers).

#### <column_type>

The T-SQL type of the column in the result set. `OPENROWSET` converts values from the underlying file to this type when it returns the results. For more information, see [Data types in Fabric Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/data-types#data-types-in-warehouse).

#### <column_path>

A dot-separated path (for example `$.description.location.lat`) used to reference nested fields in complex types like Parquet.

#### <column_ordinal>

A number representing the physical index of the column that maps to the column in the `WITH` clause.
