---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_azure_blob_storage/02_Configure_an_external_table"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-azure-blob-storage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in Azure Blob Storage - Configure an external table

[← Prerequisites](<01_Prerequisites.md>) · [PolyBase queries →](<03_PolyBase_queries.md>) · section 2/3 of [Configure PolyBase to access external data in Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - The article uses PolyBase on a SQL Server instance with Azure Blob Storage. PolyBase is suited for ad hoc queries of external tables and data import/export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-azure-blob-storage](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-azure-blob-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To query the data in your Hadoop data source, you must define an external table to use in Transact-SQL queries. The following steps describe how to configure the external table.

1. Create a database master key (DMK) on the database. The DMK is required to encrypt the credential secret.

   ```sql
   CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
   ```

1. Create a database scoped credential for Azure Blob Storage; `IDENTITY` can be anything as it's not used.

   ```sql
   -- IDENTITY: any string (this is not used for authentication to Azure storage).
   -- SECRET: your Azure storage account key.
   CREATE DATABASE SCOPED CREDENTIAL AzureStorageCredential
   WITH IDENTITY = 'user',
        SECRET = '<azure_storage_account_key>';
   ```

1. Create an external data source with [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>). When you connect to Azure Storage via the `wasb[s]` connector, authentication must be done with a storage account key, not with a shared access signature (SAS).

   ```sql
   -- LOCATION:  Azure account storage account name and blob container name.
   -- CREDENTIAL: The database scoped credential created above.
   CREATE EXTERNAL DATA SOURCE AzureStorage
   WITH (
       TYPE = HADOOP,
       LOCATION = 'wasbs://<blob_container_name>@<azure_storage_account_name>.blob.core.windows.net',
       CREDENTIAL = AzureStorageCredential
   );
   ```

1. Create an external file format with [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

   ```sql
   -- FORMAT TYPE: Type of format in Hadoop (DELIMITEDTEXT,  RCFILE, ORC, PARQUET).
   CREATE EXTERNAL FILE FORMAT TextFileFormat
   WITH (
       FORMAT_TYPE = DELIMITEDTEXT,
       FORMAT_OPTIONS (FIELD_TERMINATOR = '|', USE_TYPE_DEFAULT = TRUE)
   );
   ```

1. Create an external table pointing to data stored in Azure storage with [CREATE EXTERNAL TABLE](<../create_external_table_transact_sql/_index.md>). In this example, the external data contains car sensor data; `LOCATION` can't be `/` but `/Demo/` as in this example doesn't need to exist previously.

   ```sql
   -- LOCATION: path to file or directory that contains the data (relative to HDFS root).
   CREATE EXTERNAL TABLE [dbo].[CarSensor_Data]
   (
       SensorKey INT NOT NULL,
       CustomerKey INT NOT NULL,
       GeographyKey INT NULL,
       Speed FLOAT NOT NULL,
       YearMeasured INT NOT NULL
   )
   WITH (
       DATA_SOURCE = AzureStorage,
       LOCATION = '/Demo/',
       FILE_FORMAT = TextFileFormat
   );
   ```

1. Create statistics on an external table.

   ```sql
   CREATE STATISTICS StatsForSensors
   ON CarSensor_Data(CustomerKey, Speed);
   ```

1. Create a database master key (DMK) on the database. The DMK is required to encrypt the credential secret.

   ```sql
   CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
   ```

1. Create a database scoped credential for Azure Blob Storage using a shared access signature (SAS); `IDENTITY` can be anything as it's not used.

   ```sql
   CREATE DATABASE SCOPED CREDENTIAL AzureStorageCredential
   WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
        -- Remove ? from the beginning of the SAS token
        SECRET = '<azure_shared_access_signature>';
   ```

1. Create an external data source with [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>). When connecting to the Azure Storage via the WASB[s] connector, authentication with a shared access signature (SAS).

   ```sql
   -- LOCATION:  Azure account storage account name and blob container name.
   -- CREDENTIAL: The database scoped credential created above.
   CREATE EXTERNAL DATA SOURCE AzureStorage
   WITH (
       LOCATION = 'wasbs://<blob_container_name>@<azure_storage_account_name>.blob.core.windows.net',
       CREDENTIAL = AzureStorageCredential
   );
   ```

1. Create an external file format with [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

   ```sql
   -- FORMAT TYPE: Type of format in Hadoop (DELIMITEDTEXT,  RCFILE, ORC, PARQUET).
   CREATE EXTERNAL FILE FORMAT TextFileFormat
   WITH (
       FORMAT_TYPE = DELIMITEDTEXT,
       FORMAT_OPTIONS (FIELD_TERMINATOR = '|', USE_TYPE_DEFAULT = TRUE)
   );
   ```

1. Create an external table pointing to data stored in Azure storage with [CREATE EXTERNAL TABLE](<../create_external_table_transact_sql/_index.md>). In this example, the external data contains car sensor data; `LOCATION` can't be `/` but `/Demo/` as in this example doesn't need to exist previously.

   ```sql
   -- LOCATION: path to file or directory that contains the data (relative to HDFS root).
   CREATE EXTERNAL TABLE [dbo].[CarSensor_Data]
   (
       SensorKey INT NOT NULL,
       CustomerKey INT NOT NULL,
       GeographyKey INT NULL,
       Speed FLOAT NOT NULL,
       YearMeasured INT NOT NULL
   )
   WITH (
       DATA_SOURCE = AzureStorage,
       LOCATION = '/Demo/',
       FILE_FORMAT = TextFileFormat
   );
   ```

1. Create statistics on an external table.

   ```sql
   CREATE STATISTICS StatsForSensors
   ON CarSensor_Data(CustomerKey, Speed);
   ```
