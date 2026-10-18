---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/import_bulk_data_by_using_bulk_insert_or_open"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Find out how to use Transact-SQL statements to bulk import data from a file to a SQL Server or Azure SQL Database table, including security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article provides an overview of how to use the Transact-SQL `BULK INSERT` statement and the `INSERT...SELECT * FROM OPENROWSET(BULK...)` statement to bulk import data from a data file into a SQL Server or Azure SQL Database table. 

This article also describes security considerations for using `BULK INSERT` and `OPENROWSET(BULK...)`, and using these methods to bulk import from a remote data source.

## Sections (read in order)

1. [BULK INSERT statement + BULK INSERT examples](<01_BULK_INSERT_statement_BULK_INSERT.md>)
2. [OPENROWSET(BULK...) Function](<02_OPENROWSET_BULK_Function.md>)
3. [INSERT...SELECT * FROM OPENROWSET(BULK...) statements - examples](<03_INSERT_SELECT_FROM_OPENROWSET_BULK.md>)
4. [Security considerations](<04_Security_considerations.md>)
5. [Bulk importing to SQL Server from a remote data file](<05_Bulk_importing_to_SQL_Server_from.md>)
6. [Bulk importing from Azure Blob storage](<06_Bulk_importing_from_Azure_Blob_sto.md>)
