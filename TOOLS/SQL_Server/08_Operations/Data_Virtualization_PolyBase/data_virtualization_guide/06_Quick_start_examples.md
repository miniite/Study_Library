---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/06_Quick_start_examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Quick start examples

[← Choose your scenario](<05_Choose_your_scenario.md>) · [T-SQL building blocks for PolyBase →](<07_T_SQL_building_blocks_for_PolyBase.md>) · section 6/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Example 1: Ad hoc query on a Parquet file (OPENROWSET)

No external table needed. Works on SQL Server 2022 (16.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.

```sql
SELECT TOP 10 *
FROM OPENROWSET (
    BULK 'abs://mycontainer@mystorageaccount.blob.core.windows.net/data/sales/*.parquet',
    FORMAT = 'PARQUET'
) AS [result];
```

### Example 2: External table over CSV in Azure Blob Storage

This example works on all SQL platforms that support external tables over CSV files.

- **Step 1**: Create a database master key (DMK). This step is required because the credential stores a SAS token secret. However, you can skip this step if you use Managed Identity or Microsoft Entra authentication.

  ```sql
  CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
  ```

- **Step 2**: Create a credential with a SAS token. Omit the leading `?`.

  ```sql
  CREATE DATABASE SCOPED CREDENTIAL MyStorageCred
  WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
       SECRET = '<your_SAS_token>'; -- omit the leading '?'
  ```
  
- **Step 3**: Create an external data source.

  ```sql
  CREATE EXTERNAL DATA SOURCE MyAzureStorage
  WITH (
      LOCATION = 'abs://mycontainer@mystorageaccount.blob.core.windows.net',
      CREDENTIAL = MyStorageCred
  );
  ```
  
- **Step 4**: Create a file format for the CSV.

  ```sql
  CREATE EXTERNAL FILE FORMAT CsvFormat
  WITH (
      FORMAT_TYPE = DELIMITEDTEXT,
      FORMAT_OPTIONS (
          FIELD_TERMINATOR = ',',
          STRING_DELIMITER = '"',
          FIRST_ROW = 2
      )
  );
  ```

- **Step 5**: Create the external table.

  ```sql
  CREATE EXTERNAL TABLE dbo.SalesExternal
  (
      OrderId INT,
      OrderDate DATE,
      Amount DECIMAL (18, 2),
      Customer NVARCHAR (100)
  )
  WITH (
      DATA_SOURCE = MyAzureStorage,
      LOCATION = '/data/sales/',
      FILE_FORMAT = CsvFormat
  );
  ```

- **Step 6**: Query the external table.

  ```sql
  SELECT *
  FROM dbo.SalesExternal
  WHERE OrderDate >= '2025-01-01';
  ```

### Example 3: Query a table in another SQL Server

This example works on SQL Server 2019 (15.x) and later versions.

- **Step 1**: Create a database master key (required because the credential stores a password).

  ```sql
  CREATE MASTER KEY ENCRYPTION
  BY PASSWORD = '<password>';
  ```

- **Step 2**: Create a credential for the remote SQL Server instance.

  ```sql
  CREATE DATABASE SCOPED CREDENTIAL RemoteSqlCred
  WITH IDENTITY = 'remote_user',
       SECRET = '<password>';
  ```
  
- **Step 3**: Create the external data source.

  ```sql
  CREATE EXTERNAL DATA SOURCE RemoteSqlServer
  WITH (
      LOCATION = 'sqlserver://remote-server.contoso.com',
      PUSHDOWN = ON,
      CREDENTIAL = RemoteSqlCred
  );
  ```
  
- **Step 4**: Create the external table (three-part name in `LOCATION`).

  ```sql
  CREATE EXTERNAL TABLE dbo.RemoteCustomers
  (
      CustomerId INT,
      CustomerName NVARCHAR (200)
          COLLATE SQL_Latin1_General_CP1_CI_AS
  )
  WITH (
      DATA_SOURCE = RemoteSqlServer,
      LOCATION = 'SalesDB.dbo.Customers'
  );
  ```
  
- **Step 5**: Query across servers.

  ```sql
  SELECT c.CustomerName,
         s.Amount
  FROM dbo.RemoteCustomers AS c
       INNER JOIN dbo.LocalSales AS s
           ON c.CustomerId = s.CustomerId;
  ```

### Example 4: Export results to Parquet with CETAS

Works on SQL Server 2022 (16.x) and later versions, Azure SQL Managed Instance.

- **Step 1**: Enable CETAS (SQL Server only).

  ```sql
  EXECUTE sp_configure 'allow polybase export', 1;
  RECONFIGURE;
  ```

- **Step 2**: Create credential and data source (reuse from earlier examples).
  
- **Step 3**: Create a file format for Parquet export.

  ```sql
  CREATE EXTERNAL FILE FORMAT ParquetFormat
  WITH (
      FORMAT_TYPE = PARQUET
  );
  ```
  
- **Step 4**: Export query results.

  ```sql
  CREATE EXTERNAL TABLE dbo.Sales2025Export
  WITH (
      DATA_SOURCE = MyAzureStorage,
      LOCATION = '/exports/sales_2025.parquet',
      FILE_FORMAT = ParquetFormat
  ) AS
  SELECT *
  FROM Sales.Orders
  WHERE OrderDate >= '2025-01-01';
  ```
