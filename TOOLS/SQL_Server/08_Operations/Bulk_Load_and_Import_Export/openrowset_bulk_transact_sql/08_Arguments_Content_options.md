---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/08_Arguments_Content_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Arguments - Content options

[← Arguments - Data processing options](<07_Arguments_Data_processing_options.md>) · [Arguments - WITH schema →](<09_Arguments_WITH_schema.md>) · section 8/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### SINGLE_BLOB

Returns the contents of *data_file* as a single-row, single-column rowset of type **varbinary(max)**.

> **Important**
> Import XML data only by using the `SINGLE_BLOB` option, rather than `SINGLE_CLOB` and `SINGLE_NCLOB`, because only `SINGLE_BLOB` supports all Windows encoding conversions.

#### SINGLE_CLOB

Reads *data_file* as ASCII and returns the contents as a single-row, single-column rowset of type **varchar(max)**, using the collation of the current database.

#### SINGLE_NCLOB

Reads *data_file* as Unicode and returns the contents as a single-row, single-column rowset of type **nvarchar(max)**, using the collation of the current database.

```sql
SELECT * FROM OPENROWSET(
    BULK N'C:\Text1.txt',
    SINGLE_NCLOB
) AS Document;
```
