---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/import_bulk_data_by_using_bulk_insert_or_open/02_OPENROWSET_BULK_Function"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server - OPENROWSET(BULK...) Function

[← BULK INSERT statement + BULK INSERT examples](<01_BULK_INSERT_statement_BULK_INSERT.md>) · [INSERT...SELECT * FROM OPENROWSET(BULK...) statements - examples →](<03_INSERT_SELECT_FROM_OPENROWSET_BULK.md>) · section 2/6 of [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Find out how to use Transact-SQL statements to bulk import data from a file to a SQL Server or Azure SQL Database table, including security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `OPENROWSET` bulk rowset provider is accessed by calling the `OPENROWSET` function and specifying the `BULK` option. The `OPENROWSET(BULK...)` function allows you to access remote data by connecting to a remote data source, such as a data file, through a data provider.

To bulk import data, call `OPENROWSET(BULK...)` from a `SELECT...FROM` clause within an `INSERT` statement. 

The basic syntax for bulk importing data is:

```sql
INSERT ... SELECT * FROM OPENROWSET(BULK...)
```

When used in an `INSERT` statement, `OPENROWSET(BULK...)` supports table hints. In addition to the regular table hints, such as `TABLOCK`, the `BULK` clause can accept the following specialized table hints: 

- `IGNORE_CONSTRAINTS` (ignores only the CHECK constraints)
- `IGNORE_TRIGGERS`
- `KEEPDEFAULTS`
- `KEEPIDENTITY`

For more information, see [Table hints (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table).

For information about additional uses of the BULK option, see [OPENROWSET BULK (Transact-SQL)](<../openrowset_bulk_transact_sql/_index.md>).
