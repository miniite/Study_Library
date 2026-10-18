---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_hadoop/03_Configure_an_external_table"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-hadoop"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in Hadoop - Configure an external table

[← Enable pushdown computation](<02_Enable_pushdown_computation.md>) · [PolyBase queries →](<04_PolyBase_queries.md>) · section 3/4 of [Configure PolyBase to access external data in Hadoop](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - The article uses PolyBase on a SQL Server instance with Hadoop. PolyBase is suited for ad hoc queries of external tables and data import/export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-hadoop](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-hadoop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To query the data in your Hadoop data source, you must define an external table to use in Transact-SQL queries. The following steps describe how to configure the external table.

1. Create a master key on the database, if one doesn't already exist. You need this key to encrypt the credential secret.

   ```sql
   CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'password';
   ```

   - **PASSWORD = *\<password>***

     The password that is used to encrypt the master key in the database. The password must meet the Windows password policy requirements of the computer that is hosting the instance of SQL Server.

1. Create a database scoped credential for Kerberos-secured Hadoop clusters.

   ```sql
   CREATE DATABASE SCOPED CREDENTIAL HadoopUser1
   WITH
       IDENTITY = '<kerberos_user_name>',
       SECRET = '<kerberos_password>';
   ```

1. Create an external data source with [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>).

   - `LOCATION` (Required): Hadoop Name Node IP address and port.
   - `RESOURCE_MANAGER_LOCATION` (Optional): Hadoop Resource Manager location to enable pushdown computation.
   - `CREDENTIAL` (Optional): The database scoped credential, created previously.

   ```sql
   CREATE EXTERNAL DATA SOURCE MyHadoopCluster
   WITH (
       TYPE = HADOOP,
       LOCATION = 'hdfs://10.xxx.xx.xxx:xxxx',
       RESOURCE_MANAGER_LOCATION = '10.xxx.xx.xxx:xxxx',
       CREDENTIAL = HadoopUser1
   );
   ```

1. Create an external file format with [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

   - `FORMAT_TYPE`: Type of format in Hadoop (`DELIMITEDTEXT`, `RCFILE`, `ORC`, or `PARQUET`).

   ```sql
   CREATE EXTERNAL FILE FORMAT TextFileFormat
   WITH (
       FORMAT_TYPE = DELIMITEDTEXT,
       FORMAT_OPTIONS (FIELD_TERMINATOR = '|', USE_TYPE_DEFAULT = TRUE)
   );
   ```

1. Create an external table pointing to data stored in Hadoop with [CREATE EXTERNAL TABLE](<../create_external_table_transact_sql/_index.md>). In this example, the external data contains car sensor data.

   - `LOCATION`: The path to file or directory that contains the data (relative to HDFS root).

   ```sql
   CREATE EXTERNAL TABLE [dbo].[CarSensor_Data]
   (
       [SensorKey] INT NOT NULL,
       [CustomerKey] INT NOT NULL,
       [GeographyKey] INT NULL,
       [Speed] FLOAT NOT NULL,
       [YearMeasured] INT NOT NULL
   )
   WITH (
       DATA_SOURCE = MyHadoopCluster,
       LOCATION = '/Demo/',
       FILE_FORMAT = TextFileFormat
   );
   ```

1. Create statistics on an external table.

   ```sql
   CREATE STATISTICS StatsForSensors
   ON CarSensor_Data(CustomerKey, Speed);
   ```
