---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/17_Examples_E_Access_data_from_a_CSV"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Examples - E. Access data from a CSV file without a format file

[← Examples - D. Access data from a CSV file with a format file](<16_Examples_D_Access_data_from_a_CSV.md>) · [Examples - F. Access data from a file stored on Azure Blob Storage →](<18_Examples_F_Access_data_from_a_file.md>) · section 17/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** SQL Server only.

```sql
SELECT * FROM OPENROWSET(
   BULK 'C:\Program Files\Microsoft SQL Server\MSSQL14\MSSQL\DATA\inv-2017-01-19.csv',
   SINGLE_CLOB
) AS DATA;
```

```sql
SELECT *
FROM OPENROWSET('MSDASQL',
    'Driver={Microsoft Access Text Driver (*.txt, *.csv)}',
    'SELECT * FROM E:\Tlog\TerritoryData.csv'
);
```

> **Important**
> The ODBC driver should be 64-bit. Open the **Drivers** tab of the [Connect to an ODBC Data Source (SQL Server Import and Export Wizard)](https://learn.microsoft.com/en-us/sql/integration-services/import-export-data/connect-to-an-odbc-data-source-sql-server-import-and-export-wizard) application in Windows to verify this. There's 32-bit `Microsoft Text Driver (*.txt, *.csv)` that doesn't work with a 64-bit version of `sqlservr.exe`.
