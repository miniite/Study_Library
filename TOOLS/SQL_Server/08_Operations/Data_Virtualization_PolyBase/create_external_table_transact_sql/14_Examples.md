---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/14_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Examples

[← Limitations](<13_Limitations.md>) · [Related content →](<15_Related_content.md>) · section 14/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For more examples, see [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>) or see [Data virtualization with Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview?view=azuresql-db&preserve-view=true).

### A. Create external table for Elastic Query

```sql
CREATE EXTERNAL TABLE [dbo].[CustomerInformation]
(
    [CustomerID] INT NOT NULL,
    [CustomerName] VARCHAR (50) NOT NULL,
    [Company] VARCHAR (50) NOT NULL
)
WITH (
    DATA_SOURCE = MyElasticDBQueryDataSrc
);
```

### B. Create an external table for a sharded data source

This example remaps a remote DMV to an external table using the `SCHEMA_NAME` and `OBJECT_NAME` clauses.

```sql
CREATE EXTERNAL TABLE [dbo].[all_dm_exec_requests]
(
    [session_id] SMALLINT NOT NULL,
    [request_id] INT NOT NULL,
    [start_time] DATETIME NOT NULL,
    [status] NVARCHAR (30) NOT NULL,
    [command] NVARCHAR (32) NOT NULL,
    [sql_handle] VARBINARY (64),
    [statement_start_offset] INT,
    [statement_end_offset] INT,
    [cpu_time] INT NOT NULL
)
WITH (
    DATA_SOURCE = MyExtSrc,
    SCHEMA_NAME = 'sys',
    OBJECT_NAME = 'dm_exec_requests',
    DISTRIBUTION = ROUND_ROBIN
);
```

### C. Query external data from Azure SQL Database with an external table

1. To create a database scoped credential in Azure SQL Database, you must first create the [database master key](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql), if one doesn't already exist. A database master key is required when the credential requires `SECRET`.

   ```sql
   -- Create MASTER KEY if it doesn't exist in the database:
   CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
   ```

1. Create the database scoped credential using a SAS token. You can also use a managed identity.

   ```sql
   CREATE DATABASE SCOPED CREDENTIAL MyCredential
   WITH
       IDENTITY = 'SHARED ACCESS SIGNATURE',
       SECRET = '<KEY>'; --Removing leading '?'
   ```

1. Create the external data source using the credential.

   ```sql
   --Create external data source pointing to the file path, and referencing database-scoped credential:
   CREATE EXTERNAL DATA SOURCE MyPrivateExternalDataSource
   WITH (
       LOCATION = 'abs://public@pandemicdatalake.blob.core.windows.net/curated/covid-19/bing_covid-19_data/latest'
       CREDENTIAL = [MyCredential]
   );
   ```

1. Create an `EXTERNAL FILE FORMAT` and an `EXTERNAL TABLE`, to query the data as if's a local table.

   ```sql
   -- Or, create an EXTERNAL FILE FORMAT and an EXTERNAL TABLE

   --Create external file format
   CREATE EXTERNAL FILE FORMAT DemoFileFormat
   WITH (
       FORMAT_TYPE = PARQUET
   );

   --Create external table:
   CREATE EXTERNAL TABLE tbl_TaxiRides
   (
       vendorID VARCHAR (100) COLLATE Latin1_General_BIN2,
       tpepPickupDateTime DATETIME2,
       tpepDropoffDateTime DATETIME2,
       passengerCount INT,
       tripDistance FLOAT,
       puLocationId VARCHAR (8000),
       doLocationId VARCHAR (8000),
       startLon FLOAT,
       startLat FLOAT,
       endLon FLOAT,
       endLat FLOAT,
       rateCodeId SMALLINT,
       storeAndFwdFlag VARCHAR (8000),
       paymentType VARCHAR (8000),
       fareAmount FLOAT,
       extra FLOAT,
       mtaTax FLOAT,
       improvementSurcharge VARCHAR (8000),
       tipAmount FLOAT,
       tollsAmount FLOAT,
       totalAmount FLOAT
   )
   WITH (
       DATA_SOURCE = NYCTaxiExternalDataSource,
       LOCATION = 'yellow/puYear = */puMonth = */*.parquet',
       FILE_FORMAT = MyFileFormat
   );

   --Then, query the data via an external table with T-SQL:
   SELECT TOP 10 *
   FROM tbl_TaxiRides;
   ```
