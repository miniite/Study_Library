---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/overview/01_What_is_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PolyBase overview - What is PolyBase?

[← overview](<_index.md>) · [Why use PolyBase? →](<02_Why_use_PolyBase.md>) · section 1/4 of [PolyBase overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Overview of PolyBase in SQL Server - supported connectors, version enhancements, installation steps, and upgrade guidance for data virtualization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PolyBase enables your SQL Server instance to query data with Transact-SQL (T-SQL) directly from SQL Server, Oracle, Teradata, MongoDB, Hadoop clusters, Cosmos DB, and S3-compatible object storage without separately installing client connection software. You can also use the generic ODBC connector to connect to additional providers using third-party ODBC drivers. PolyBase allows T-SQL queries to join the data from external sources to relational tables in an instance of SQL Server.

PolyBase also supports querying semi-structured and structured file-based data formats such as CSV, Parquet, JSON, and Delta Lake files. This enables seamless integration of file-based data into your T-SQL workflows.

A key use case for data virtualization with the PolyBase feature is to allow the data to stay in its original location and format. You can virtualize the external data through the SQL Server instance, so that it can be queried in place like any other table in SQL Server. This process minimizes the need for ETL processes for data movement. This data virtualization scenario is possible with the use of PolyBase connectors.

### Supported SQL products and services

PolyBase provides these same functionalities for the following SQL products from Microsoft:

- SQL Server 2016 (13.x) and later versions (Windows)
- SQL Server 2019 (15.x) and later versions (Windows and Linux)
- Azure SQL Managed Instance, for details, review [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview)
- Azure SQL Database, for details, review [Data virtualization with Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview)
- Azure Synapse Analytics (for dedicated SQL pools)

  - Data virtualization in Azure Synapse Analytics is available in two modes, PolyBase and native. For more information, see [Use external tables with Synapse SQL](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/develop-tables-external-tables).

### SQL Server 2025 PolyBase enhancements

| New to SQL Server 2025 (17.x) | Details |
| --- | --- |
| Native support for CSV, Parquet, & Delta <sup>1</sup> | PolyBase Query Service for External Data installation is no longer required to use `OPENROWSET`, `CREATE EXTERNAL TABLE`, or `CREATE EXTERNAL TABLE AS SELECT` with the following types of external data: Parquet, Delta, Azure Blob Storage (ABS), Azure Data Lake Storage (ADLS), or S3-Compatible Object storage. |
| Use generic ODBC data sources on Linux | For more information, see [Configure PolyBase to access external data with ODBC generic types](<../polybase_configure_odbc_generic/_index.md>). |
| [TDS 8.0 support](https://learn.microsoft.com/en-us/sql/relational-databases/security/networking/tds-8) | PolyBase uses a secure-by-default configuration with ODBC Driver for SQL Server version 18 and `Encrypt=Yes` (Mandatory). Unlike other SQL Server features, PolyBase allows `TrustServerCertificate=True` for self-signed certificate scenarios. To enforce TLS 1.3 and strict encryption with TDS 8.0, set `Encrypt=Strict` and `TrustServerCertificate=No`. For more information, see [CREATE EXTERNAL DATA SOURCE - CONNECTION_OPTIONS](<../create_external_data_source_transact_sql/_index.md>). Review [Breaking changes to Database Engine features in SQL Server 2025](https://learn.microsoft.com/en-us/sql/database-engine/breaking-changes-to-database-engine-features-in-sql-server-2025). |
| Managed Identity | Managed Identity is available for SQL Server enabled by Azure Arc and SQL Server 2025 on Azure VMs. |

<sup>1</sup> On SQL Server 2025 (17.x), PolyBase Query Service for External Data is still required to connect with other databases. For example: SQL Server, Oracle, DB2, Teradata, MongoDB, or ODBC.

### SQL Server 2022 PolyBase enhancements

| New to SQL Server 2022 (16.x) | Details |
| --- | --- |
| S3-compatible object storage | SQL Server 2022 (16.x) adds new connector, S3-compatible object storage, using the S3 REST API. You can use both [OPENROWSET](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-transact-sql) and [CREATE EXTERNAL TABLE](<../create_external_table_transact_sql/_index.md>) to query data files in S3-compatible object storage. |
| Some connectors separate from PolyBase services | The S3-compatible object storage connector, ADSL Gen2, and Azure Blob Storage, are no longer dependent of PolyBase services. PolyBase services must still run to support connectivity with Oracle, Teradata, MongoDB, and Generic ODBC. The PolyBase feature must still be installed on your SQL Server instance. |
| Parquet file format | PolyBase is now capable of querying data from Parquet files stored on S3-compatible object storage. For more information, see to [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>). |
| Delta table format | PolyBase is now capable of querying (read-only) data from Delta Table format stored on S3-compatible object storage, Azure Storage Account V2, and Azure Data Lake Storage Gen2. For more information, see to [Virtualize delta table with PolyBase](<../virtualize_delta.md>) |
| Create External Table as Select (CETAS) | PolyBase can now use CETAS to create an external table and then export, in parallel, the result of a Transact-SQL `SELECT` statement to Azure Data Lake Storage Gen2, Azure Storage Account V2, and S3-compatible object storage. For more information, see [CREATE EXTERNAL TABLE AS SELECT (CETAS)](<../create_external_table_as_select_transact_sql/_index.md>). |

For more new features of SQL Server 2022 (16.x), see [What's new in SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2022).

> **Tip**
> For a tutorial of PolyBase features and capabilities in SQL Server 2022 (16.x), see [Get started with PolyBase in SQL Server 2022](<../polybase_get_started/_index.md>).

### PolyBase connectors

The PolyBase feature provides connectivity to the following external data sources:

| External data sources | SQL Server 2016-2019 with PolyBase | SQL Server 2022 (16.x) with PolyBase | Azure Synapse Analytics |
| --- | --- | --- | --- |
| Oracle, MongoDB, Teradata | Read | Read | No |
| Generic ODBC | Read (Windows Only) | Read (Windows Only) | No |
| Azure Storage | Read/Write | Read/Write | Read/Write |
| Hadoop | Read/Write | No | No |
| SQL Server | Read | Read | No |
| S3-compatible object storage | No | Read/Write | No |

- SQL Server 2022 (16.x) and later versions don't support Hadoop.
- SQL Server 2016 (13.x) introduced PolyBase with support for connections to Hadoop and Azure Blob Storage.
- SQL Server 2019 (15.x) introduced more connectors, including SQL Server, Oracle, Teradata, and MongoDB.
- SQL Server 2022 (16.x) introduced the S3-compatible storage connector.
- SQL Server 2019 (15.x) Cumulative update 19 introduced support for Oracle TNS.
- SQL Server 2022 (16.x) Cumulative update 2 introduced support for Oracle TNS.

Examples of external connectors include:

- [SQL Server](<../polybase_configure_sql_server.md>)
- [Oracle](<../polybase_configure_oracle.md>)
- [Teradata](<../polybase_configure_teradata.md>)
- [MongoDB](<../polybase_configure_mongodb.md>)
- [Hadoop](<../polybase_configure_hadoop/_index.md>) <sup>1</sup>
- [S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>)
- [CSV file](<../virtualize_csv.md>)

<sup>1</sup> PolyBase supports two Hadoop providers, Hortonworks Data Platform (HDP) and Cloudera Distributed Hadoop (CDH), through SQL Server 2019. SQL Server support for HDFS Cloudera (CDP) and Hortonworks (HDP) external data sources has been retired, and isn't included in SQL Server 2022 (16.x) and later versions. For more information, see [Big data options on the Microsoft SQL Server platform](https://learn.microsoft.com/en-us/sql/big-data-cluster/big-data-options).

To use PolyBase in an instance of SQL Server:

1. [Install PolyBase on Windows](<../polybase_installation/_index.md>) or [Install PolyBase on Linux](<../polybase_linux_setup/_index.md>).
1. Starting with SQL Server 2019 (15.x), [enable PolyBase in sp_configure](<../polybase_installation/_index.md>), if necessary.
1. Create an [external data source](<../create_external_data_source_transact_sql/_index.md>).
1. Create an [external table](<../create_external_table_transact_sql/_index.md>).

### Azure integration

With the underlying help of PolyBase, T-SQL queries can also import and export data from Azure Blob Storage. Further, PolyBase enables Azure Synapse Analytics to import and export data from Azure Data Lake Store, and from Azure Blob Storage.
