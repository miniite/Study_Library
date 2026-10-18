---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/import_bulk_data_by_using_bulk_insert_or_open/05_Bulk_importing_to_SQL_Server_from"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server - Bulk importing to SQL Server from a remote data file

[← Security considerations](<04_Security_considerations.md>) · [Bulk importing from Azure Blob storage →](<06_Bulk_importing_from_Azure_Blob_sto.md>) · section 5/6 of [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Find out how to use Transact-SQL statements to bulk import data from a file to a SQL Server or Azure SQL Database table, including security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use `BULK INSERT` or `INSERT...SELECT * FROM OPENROWSET(BULK...)` to bulk import data from another computer, the data file must be shared between the two computers. To specify a shared data file, use its universal naming convention (UNC) name, which takes the general form, `\\Servername\Sharename\Path\Filename`. 

Additionally, the account used to access the data file must have the permissions that are required for reading the file on the remote disk.

For example, the following `BULK INSERT` statement bulk imports data into the `SalesOrderDetail` table of the `AdventureWorks` database from a data file that is named `newdata.txt`. This data file resides in a shared folder named `\dailyorders` on a network share directory named `salesforce` on a system named `computer2`.

```sql
BULK INSERT AdventureWorks2022.Sales.SalesOrderDetail
   FROM '\\computer2\salesforce\dailyorders\neworders.txt';
```

> **Note**
> This restriction does not apply to the `bcp` utility because the client reads the file independently of SQL Server.
