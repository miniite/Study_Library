---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/30_Examples_Bulk_operations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Examples: Bulk operations

[← Examples](<29_Examples.md>) · [Examples: Azure SQL Edge →](<31_Examples_Azure_SQL_Edge.md>) · section 30/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Don't add a trailing `/`, file name, or shared access signature parameters at the end of the `LOCATION` URL when configuring an external data source for bulk operations.

### C. Create an external data source for bulk operations retrieving data from Azure Storage

Use the following data source for bulk operations using [BULK INSERT](<../../Bulk_Load_and_Import_Export/bulk_insert_transact_sql/_index.md>) or [OPENROWSET BULK](<../../Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/_index.md>). The credential must set `SHARED ACCESS SIGNATURE` as the identity, mustn't have the leading `?` in the SAS token, must have at least read permission on the file that should be loaded (for example `srt=o&sp=r`), and the expiration period should be valid (all dates are in UTC time). For more information on shared access signatures, see [Using Shared Access Signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview).

Create external data source for Azure Blob Storage (ABS) using Managed Identity:

```sql
CREATE DATABASE SCOPED CREDENTIAL DSC_MI
WITH IDENTITY = 'Managed Identity';

--Create external data source pointing to the file path, and referencing database-scoped credential:
CREATE EXTERNAL DATA SOURCE PrivateABS
WITH (
    LOCATION = 'abs://<container>@<storage_account_name>.blob.core.windows.net/',
    CREDENTIAL = [DSC_MI]
);
```

Create external data source for Azure Data Lake Gen2 (ADLS) using User Identity:

```sql
CREATE DATABASE SCOPED CREDENTIAL DSC_ADLS
WITH IDENTITY = 'User Identity';

--Create external data source pointing to the file path, and referencing database-scoped credential:
CREATE EXTERNAL DATA SOURCE PrivateADLS
WITH (
    LOCATION = 'adls://<container>@<storage_account_name>.dfs.core.windows.net/',
    CREDENTIAL = [DSC_ADLS]
);
```

To see this example in use, see [BULK INSERT](<../../Bulk_Load_and_Import_Export/bulk_insert_transact_sql/_index.md>).
