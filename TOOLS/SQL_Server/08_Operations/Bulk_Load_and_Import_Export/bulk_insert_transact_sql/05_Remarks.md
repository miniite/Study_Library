---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/bulk_insert_transact_sql/05_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BULK INSERT (Transact-SQL) - Remarks

[← Data types](<04_Data_types.md>) · [Performance considerations →](<06_Performance_considerations.md>) · section 5/8 of [BULK INSERT (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Transact-SQL reference for the BULK INSERT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a comparison of the `BULK INSERT` statement, the `INSERT ... SELECT * FROM OPENROWSET(BULK...)` statement, and the `bcp` command, see [Bulk Import and Export of Data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/bulk-import-and-export-of-data-sql-server).

For information about preparing data for bulk import, see [Prepare data for bulk export or import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/prepare-data-for-bulk-export-or-import-sql-server).

The `BULK INSERT` statement can be executed within a user-defined transaction to import data into a table or view. Optionally, to use multiple matches for bulk importing data, a transaction can specify the `BATCHSIZE` clause in the `BULK INSERT` statement. If a multiple-batch transaction is rolled back, every batch that the transaction sent to SQL Server is rolled back.

## Interoperability

### Import data from a CSV file

Beginning with SQL Server 2017 (14.x), `BULK INSERT` supports the CSV format, as does Azure SQL Database.

Before SQL Server 2017 (14.x), comma-separated value (CSV) files aren't supported by SQL Server bulk-import operations. However, in some cases, a CSV file can be used as the data file for a bulk import of data into SQL Server. For information about the requirements for importing data from a CSV data file, see [Prepare data for bulk export or import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/prepare-data-for-bulk-export-or-import-sql-server).

## Log behavior

For information about when row-insert operations that are performed by bulk import into SQL Server are logged in the transaction log, see [Prerequisites for minimal logging in bulk import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/prerequisites-for-minimal-logging-in-bulk-import). Minimal logging isn't supported in Azure SQL Database.

## Limitations

When using a format file with `BULK INSERT`, you can specify up to 1,024 fields only. This is same as the maximum number of columns allowed in a table. If you use a format file with `BULK INSERT` with a data file that contains more than 1,024 fields, `BULK INSERT` generates the 4822 error. The [bcp utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility) doesn't have this limitation, so for data files that contain more than 1,024 fields, use `BULK INSERT` without a format file or use the **bcp** command.
