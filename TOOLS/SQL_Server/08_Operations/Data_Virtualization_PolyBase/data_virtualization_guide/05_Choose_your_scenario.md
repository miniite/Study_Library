---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/05_Choose_your_scenario"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Choose your scenario

[← Query external data](<04_Query_external_data.md>) · [Quick start examples →](<06_Quick_start_examples.md>) · section 5/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that you understand the three approaches, use one of the following guides to implement your specific use case.

### Query files (Parquet, CSV, or Delta)

If your data is in Parquet, CSV, or Delta files on Azure Blob Storage, ADLS Gen2, S3-compatible storage, or OneLake, follow one of these guides:

| Scenario | Recommended guide | Platforms |
| --- | --- | --- |
| **Quick ad hoc query** on a Parquet or CSV file | Use `OPENROWSET`. No external table needed | SQL Server 2022 (16.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, SQL database in Fabric |
| **Repeated queries** on Parquet files with a persistent schema | Create an external table over Parquet | SQL Server 2022 (16.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, SQL database in Fabric |
| **Query CSV files** with an external table | Create an external table with a file format for delimited text | SQL Server 2019 (15.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, SQL database in Fabric |
| **Query Delta Lake tables** | Create an external table with `FILE_FORMAT = DeltaLakeFileFormat` | SQL Server 2022 (16.x) and later versions |
| **Export query results** to Parquet or CSV files (CETAS) | Use `CREATE EXTERNAL TABLE AS SELECT` | SQL Server 2022 (16.x) and later versions, Azure SQL Managed Instance |

- For a quick ad hoc query on a Parquet or CSV file, use `OPENROWSET`. This method doesn't require an external table. SQL Server 2022 (16.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric support this pattern.
- For repeated queries on Parquet files with a persistent schema, use an external table over Parquet. SQL Server 2022 (16.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric support this pattern.
- For a query on CSV files, use an external table with a file format for delimited text. SQL Server 2019 (15.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric support this pattern.
- For a query on Delta Lake tables, use an external table with `FILE_FORMAT = DeltaLakeFileFormat`. SQL Server 2022 (16.x) and later versions support this pattern.
- For exporting query results to Parquet or CSV files, use `CREATE EXTERNAL TABLE AS SELECT`. SQL Server 2022 (16.x) and later versions and Azure SQL Managed Instance support this pattern.

You can also follow one of these step-by-step tutorials:

| Tutorial | Description |
| --- | --- |
| [Get started with PolyBase in SQL Server 2022](<../polybase_get_started/_index.md>) | Covers `OPENROWSET` with Parquet and CSV, external tables, and folder navigation. |
| [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>) | Tutorial for SQL Server 2022 (16.x) and later versions. |
| [Virtualize CSV file with PolyBase](<../virtualize_csv.md>) | Tutorial for SQL Server 2022 (16.x) and later versions. |
| [Virtualize delta table with PolyBase](<../virtualize_delta.md>) | Tutorial for SQL Server 2022 (16.x) and later versions. |
| [Data virtualization with Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview) | Azure SQL Database guide for Parquet and CSV. |
| [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview) | Azure SQL Managed Instance guide for Parquet, CSV, and CETAS. |
| [Data virtualization in SQL database in Fabric](https://learn.microsoft.com/en-us/fabric/database/sql/data-virtualization) | SQL database in Fabric guide for OneLake files. |

### Connect to another SQL Server instance, Azure SQL Database, or SQL Managed Instance

In SQL Server 2019 (15.x) and later versions, PolyBase can query tables in another SQL Server instance, Azure SQL Database, or Azure SQL Managed Instance, without using linked servers.

> **Important**
> The `sqlserver://` connector isn't supported in SQL database in Fabric. PolyBase RDBMS connectors use SQL authentication through `CREATE DATABASE SCOPED CREDENTIAL` and don't support Microsoft Entra ID, Managed Identity, or service principal authentication. Because SQL database in Fabric requires Microsoft Entra authentication, you can't connect to it using PolyBase.

| Step | What to do |
| --- | --- |
| 1. Install PolyBase | [Install PolyBase on Windows](<../polybase_installation/_index.md>) or [Install PolyBase on Linux](<../polybase_linux_setup/_index.md>) |
| 2. Create a credential | `CREATE DATABASE SCOPED CREDENTIAL` with the target login |
| 3. Create an external data source | `CREATE EXTERNAL DATA SOURCE ... WITH (LOCATION = 'sqlserver://<server>')` |
| 4. Create an external table | `CREATE EXTERNAL TABLE ... WITH (LOCATION = '<db>.<schema>.<table>')` |
| 5. Query | `SELECT * FROM <external_table>` |

- 1. Install PolyBase on Windows or Linux by using [Install PolyBase on Windows](<../polybase_installation/_index.md>) or [Install PolyBase on Linux](<../polybase_linux_setup/_index.md>) before you configure access to external SQL data.
- 2. Create a database-scoped credential with the target login by using `CREATE DATABASE SCOPED CREDENTIAL` so the engine can authenticate to the remote server.
- 3. Create an external data source for the remote SQL Server by using `CREATE EXTERNAL DATA SOURCE ... WITH (LOCATION = 'sqlserver://<server>')`.
- 4. Create an external table by using `CREATE EXTERNAL TABLE ... WITH (LOCATION = '<db>.<schema>.<table>')` to represent the remote table.
- 5. Query the external table by using `SELECT * FROM <external_table>`.

> **Tip**
> The SQL Server connector (`sqlserver://`) also works for Azure SQL Database and Azure SQL Managed Instance. Use the same steps, and set `LOCATION` to the Azure SQL Database or Azure SQL Managed Instance endpoint (for example, `sqlserver://myserver.database.windows.net`).

For a detailed guide, see [Configure PolyBase to access external data in SQL Server](<../polybase_configure_sql_server.md>).

### Connect to Oracle, Teradata, or MongoDB

SQL Server 2019 (15.x) and later versions can query Oracle, Teradata, MongoDB, and Cosmos DB through PolyBase ODBC connectors.

| Data source | Guide | Requirements |
| --- | --- | --- |
| Oracle | [Configure PolyBase to access external data in Oracle](<../polybase_configure_oracle.md>) | SQL Server 2019 (15.x) and later versions, Oracle client drivers |
| Teradata | [Configure PolyBase to access external data in Teradata](<../polybase_configure_teradata.md>) | SQL Server 2019 (15.x) and later versions, Teradata ODBC driver |
| MongoDB / Cosmos DB | [Configure PolyBase to access external data in MongoDB](<../polybase_configure_mongodb.md>) | SQL Server 2019 (15.x) and later versions, MongoDB ODBC driver |
| Any ODBC source | [Configure PolyBase to access external data with ODBC generic types](<../polybase_configure_odbc_generic/_index.md>) | SQL Server 2019 (15.x) and later versions (Windows)<br /><br />(Linux beginning with SQL Server 2025 (17.x)) |

- Oracle data sources use the [Configure PolyBase to access external data in Oracle](<../polybase_configure_oracle.md>) guide and require SQL Server 2019 (15.x) and later versions and Oracle client drivers.
- Teradata data sources use the [Configure PolyBase to access external data in Teradata](<../polybase_configure_teradata.md>) guide and require SQL Server 2019 (15.x) and later versions and the Teradata ODBC driver.
- MongoDB or Cosmos DB data sources use the [Configure PolyBase to access external data in MongoDB](<../polybase_configure_mongodb.md>) guide and require SQL Server 2019 (15.x) and later versions and the MongoDB ODBC driver.
- Any ODBC source can use the [Configure PolyBase to access external data with ODBC generic types](<../polybase_configure_odbc_generic/_index.md>) guide and requires SQL Server 2019 (15.x) and later versions on Windows or SQL Server 2025 (17.x) and later versions on Linux.

### Connect to Azure Blob Storage or ADLS Gen2

| SQL platform | Authentication options | Guide |
| --- | --- | --- |
| SQL Server 2022 (16.x) and later versions | SAS token, access key, Managed Identity (beginning with SQL Server 2025 (17.x)) | [Configure PolyBase to access external data in Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>) |
| SQL Server 2019 (15.x) | Access key (via Hadoop connector) | [Configure PolyBase to access external data in Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>) |
| Azure SQL Database | SAS token, Managed Identity, Microsoft Entra pass-through | [Data virtualization with Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview) |
| Azure SQL Managed Instance | SAS token, Managed Identity | [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview) |

- SQL Server 2022 and later versions support Azure Blob Storage or ADLS Gen2 authentication by using SAS tokens, access keys, or Managed Identity beginning with SQL Server 2025 (17.x). For more information, see [Configure PolyBase to access external data in Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>).
- SQL Server 2019 supports Azure Blob Storage or ADLS Gen2 by using an access key through the Hadoop connector. For more information, see [Configure PolyBase to access external data in Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>).
- Azure SQL Database supports Azure Blob Storage or ADLS Gen2 by using SAS tokens, Managed Identity, or Microsoft Entra pass-through authentication. For more information, see [Data virtualization with Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview).
- Azure SQL Managed Instance supports Azure Blob Storage or ADLS Gen2 by using SAS tokens or Managed Identity. For more information, see [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview).

In SQL Server 2022 (16.x), the URI prefixes changed. When migrating from SQL Server 2019 (15.x) or earlier versions:

- **Azure Blob Storage**: Change `wasb[s]://` to `abs://`
- **ADLS Gen2**: Change `abfs[s]://` to `adls://`

For more information, see [Configure PolyBase to access external data in Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>).

### Connect to S3-compatible object storage

SQL Server 2022 (16.x) and later versions support S3-compatible storage, such as Amazon S3, MinIO, and Ceph.

For more information, see [Configure PolyBase to access external data in S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>).

### Export data with CREATE EXTERNAL TABLE AS SELECT (CETAS)

CETAS exports query results to external files (Parquet or CSV) in Azure Blob Storage, ADLS Gen2, or S3-compatible storage.

| SQL platform | Supported | Export formats | Notes |
| --- | --- | --- | --- |
| SQL Server 2022 (16.x) and later versions. Export to ADLS Gen2 with CETAS requires SQL Server 2022 CU5 or later version. | Yes | Parquet, CSV | Requires [Server configuration: allow polybase export](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/allow-polybase-export). |
| Azure SQL Managed Instance | Yes | Parquet, CSV | [Disabled by default](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview#cetas) |
| Azure SQL Database | No | None | Not available |
| SQL database in Fabric | No | None | Not available |

- SQL Server 2022 and later versions support CETAS and export Parquet and CSV files. The [Server configuration: allow polybase export](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/allow-polybase-export) setting is required. CETAS export to ADLS Gen2 isn't available in SQL Server 2022 releases before CU5.
- Azure SQL Managed Instance supports CETAS and exports Parquet and CSV files. The [Disabled by default](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview#cetas) guidance describes its default state.
- Azure SQL Database doesn't support CETAS.
- SQL database in Fabric doesn't support CETAS.

For the Transact-SQL reference, see [CREATE EXTERNAL TABLE AS SELECT (CETAS)](<../create_external_table_as_select_transact_sql/_index.md>).
