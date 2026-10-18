---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/bulk_insert_transact_sql/08_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BULK INSERT (Transact-SQL) - Examples

[← Security](<07_Security.md>) · [overview ↑](<_index.md>) · section 8/8 of [BULK INSERT (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Transact-SQL reference for the BULK INSERT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The code samples in this article use the `AdventureWorks2025`, `AdventureWorksDW2025`, or `AdventureWorksLT2025` sample database, which you can download from the [Azure Data SQL Samples Repository](https://github.com/microsoft/sql-server-samples) GitHub repository.

> **Important**
> Azure SQL Database and Fabric Warehouse support only reading from Azure Storage.

### A. Use pipes to import data from a file

The following example imports order detail information into the `AdventureWorks2022.Sales.SalesOrderDetail` table from the specified data file by using a pipe (`|`) as the field terminator and `|\n` as the row terminator.

```sql
BULK INSERT AdventureWorks2022.Sales.SalesOrderDetail
FROM 'f:\orders\lineitem.tbl'
WITH (FIELDTERMINATOR = ' |', ROWTERMINATOR = ' |\n');
```

### B. Use the FIRE_TRIGGERS argument

The following example specifies the `FIRE_TRIGGERS` argument.

```sql
BULK INSERT AdventureWorks2022.Sales.SalesOrderDetail
FROM 'f:\orders\lineitem.tbl'
WITH (FIELDTERMINATOR = ' |', ROWTERMINATOR = ':\n', FIRE_TRIGGERS);
```

### C. Use line feed as a row terminator

The following example imports a file that uses the line feed as a row terminator such as a UNIX output:

```sql
DECLARE @bulk_cmd AS VARCHAR (1000);

SET @bulk_cmd = 'BULK INSERT AdventureWorks2022.Sales.SalesOrderDetail
FROM ''<drive>:\<path>\<filename>''
WITH (ROWTERMINATOR = ''' + CHAR(10) + ''')';

EXECUTE (@bulk_cmd);
```

> **Note**
> On Windows, `\n` is automatically replaced with `\r\n`.

### D. Specify a code page

The following example shows how to specify a code page.

```sql
BULK INSERT MyTable
FROM 'D:\data.csv'
WITH (CODEPAGE = '65001', DATAFILETYPE = 'char', FIELDTERMINATOR = ',');
```

### E. Import data from a CSV file

The following example shows how to specify a CSV file, skipping the header (first row), using `;` as field terminator and `0x0a` as line terminator:

```sql
BULK INSERT Sales.Invoices
FROM '\\share\invoices\inv-2016-07-25.csv'
WITH (
    FORMAT = 'CSV',
    FIRSTROW = 2,
    FIELDQUOTE = '\',
    FIELDTERMINATOR = ';',
    ROWTERMINATOR = '0x0a'
);
```

The following example shows how to specify a CSV file in UTF-8 format (using a `CODEPAGE` of `65001`), skipping the header (first row), using `;` as field terminator and `0x0a` as line terminator:

```sql
BULK INSERT Sales.Invoices
FROM '\\share\invoices\inv-2016-07-25.csv'
WITH (
    CODEPAGE = '65001',
    FORMAT = 'CSV',
    FIRSTROW = 2,
    FIELDQUOTE = '\',
    FIELDTERMINATOR = ';',
    ROWTERMINATOR = '0x0a'
);
```

<a id="f-import-data-from-a-file-in-azure-blob-storage"></a>

### F. Import data from a file in Azure Storage

#### Load data from a CSV in Azure Storage with SAS token

The following example shows how to load data from a CSV file in an Azure Storage location on which you've created a Shared Access Signature (SAS). The Azure Storage location is configured as an external data source, which requires a database scoped credential using a SAS key that's encrypted using a DMK in the user database.

> **Note**
> Make sure that you don't have a leading `?` in the SAS token, and that you have at least read permission on the object that should be loaded `srt=o&sp=r`, and that expiration period is valid (all dates are in UTC time).

(Optional) A DMK isn't required if a `DATABASE SCOPED CREDENTIAL` isn't required, because the blob is configured for public (anonymous) access.

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
```

(Optional) A `DATABASE SCOPED CREDENTIAL` isn't required because the blob is configured for public (anonymous) access.

Don't include a leading `?` in the SAS token. Make sure that you have at least read permission on the object that should be loaded (`srt=o&sp=r`), and that the expiration period is valid (all dates are in UTC time).

```sql
CREATE DATABASE SCOPED CREDENTIAL MyAzureBlobStorageCredential
WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
     SECRET = '******srt = sco&sp = rwac&se = 2017-02-01T00:55:34Z&st = 2016-12-29T16:55:34Z***************';
```

> **Note**
> `CREDENTIAL` isn't required if a blob is configured for public (anonymous) access.

```sql
CREATE EXTERNAL DATA SOURCE MyAzureBlobStorage
WITH (
    TYPE = BLOB_STORAGE,
    LOCATION = 'https://****************.blob.core.windows.net/invoices',
    CREDENTIAL = MyAzureBlobStorageCredential
);

BULK INSERT Sales.Invoices
FROM 'inv-2017-12-08.csv'
WITH (DATA_SOURCE = 'MyAzureBlobStorage');
```

#### Load data from a CSV in Azure Storage with a managed identity

The following example shows how to use the `BULK INSERT` command to load data from a CSV file in an Azure Storage location using Managed Identity. The Azure Storage location is configured as an external data source.

(Optional) A DMK isn't required if a `DATABASE SCOPED CREDENTIAL` isn't required, because the blob is configured for public (anonymous) access.

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
```

(Optional) A `DATABASE SCOPED CREDENTIAL` isn't required, because the blob is configured for public (anonymous) access:

```sql
CREATE DATABASE SCOPED CREDENTIAL MyAzureBlobStorageCredential
WITH IDENTITY = 'Managed Identity';
```

Grant the Storage Blob Data Contributor role, to provide read/write access to the managed identity for the necessary Azure Storage containers.

> **Note**
> `CREDENTIAL` isn't required if a blob is configured for public (anonymous) access.

```sql
CREATE EXTERNAL DATA SOURCE MyAzureBlobStorage
WITH (
    TYPE = BLOB_STORAGE,
    LOCATION = 'https://****************.blob.core.windows.net/invoices',
    CREDENTIAL = MyAzureBlobStorageCredential
);

BULK INSERT Sales.Invoices
FROM 'inv-2017-12-08.csv'
WITH (DATA_SOURCE = 'MyAzureBlobStorage');
```

> **Important**
> Managed identity applies to SQL Server 2025 (17.x) and later versions, and Azure SQL.

### G. Import data from a file in Azure Storage and specify an error file

The following example shows how to load data from a CSV file in an Azure Storage location, which is configured as an external data source, and also specifying an error file. You need a database scoped credential using a shared access signature. If running on Azure SQL Database, `ERRORFILE` option should be accompanied by `ERRORFILE_DATA_SOURCE`, otherwise the import might fail with permissions error. The file specified in `ERRORFILE` shouldn't exist in the container.

```sql
BULK INSERT Sales.Invoices
FROM 'inv-2017-12-08.csv'
WITH (
    DATA_SOURCE = 'MyAzureInvoices',
    FORMAT = 'CSV',
    ERRORFILE = 'MyErrorFile',
    ERRORFILE_DATA_SOURCE = 'MyAzureInvoices'
);
```

For complete `BULK INSERT` examples including configuring the credential and external data source, see [Examples of bulk access to data in Azure Storage](<../examples_of_bulk_access_to_data_in_azure_blob.md>).

### More examples

Other `BULK INSERT` examples are provided in the following articles:

- [Examples of bulk import and export of XML documents](<../examples_of_bulk_import_and_export_of_xml_doc.md>)
- [Keep identity values when bulk importing data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-identity-values-when-bulk-importing-data-sql-server)
- [Keep nulls or default values during bulk import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server)
- [Specify field and row terminators](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-field-and-row-terminators-sql-server)
- [Use a format file to bulk import data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-bulk-import-data-sql-server)
- [Use character format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-character-format-to-import-or-export-data-sql-server)
- [Use native format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-native-format-to-import-or-export-data-sql-server)
- [Use Unicode character format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-character-format-to-import-or-export-data-sql-server)
- [Use Unicode Native Format to Import or Export Data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-native-format-to-import-or-export-data-sql-server)
- [Use a format file to skip a table column](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-skip-a-table-column-sql-server)
- [Use a format file to map table columns to data-file fields](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-map-table-columns-to-data-file-fields-sql-server)

## Related content

- [Bulk import and export of data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/bulk-import-and-export-of-data-sql-server)
- [bcp utility](https://learn.microsoft.com/en-us/sql/tools/bcp/bcp-utility)
- [Format files to import or export data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/format-files-for-importing-or-exporting-data-sql-server)
- [INSERT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql)
- [OPENROWSET (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-transact-sql)
- [Prepare data for bulk export or import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/prepare-data-for-bulk-export-or-import-sql-server)
- [sys.sp_tableoption (Transact-SQL)](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_tableoption_transact_sql/_index.md>)
