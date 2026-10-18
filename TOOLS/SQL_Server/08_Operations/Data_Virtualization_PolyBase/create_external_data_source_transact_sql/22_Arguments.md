---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/22_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Arguments

[← Overview: SQL Server 2025](<21_Overview_SQL_Server_2025.md>) · [Permissions →](<23_Permissions.md>) · section 22/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### data_source_name

Specifies the user-defined name for the data source. The name must be unique within the database in SQL Server.

#### LOCATION = '*\<prefix>://\<path[:port]>*'

Provides the connectivity protocol and path to the external data source.

| External data source | Connector location prefix | Location path | Supported locations by product / service | Authentication |
| --- | --- | --- | --- | ---: |
| Azure Storage Account(V2) | `abs` | `abs://<container_name>@<storage_account_name>.blob.core.windows.net/`<br />or<br />`abs://<storage_account_name>.blob.core.windows.net/<container_name>` | Starting with SQL Server 2022 (16.x)<br />Hierarchical Namespace is supported. | Shared access signature (SAS)<br />or<br />[PolyBase support for Managed Identity to Azure Storage](<../managed_identity.md>) <sup>1</sup> |
| Azure Data Lake Storage Gen2 | `adls` | `adls://<container_name>@<storage_account_name>.dfs.core.windows.net/`<br />or<br />`adls://<storage_account_name>.dfs.core.windows.net/<container_name>` | Starting with SQL Server 2022 (16.x) | Shared access signature (SAS)<br />or<br />[PolyBase support for Managed Identity to Azure Storage](<../managed_identity.md>) <sup>1</sup> |
| SQL Server | `sqlserver` | `<server_name>[\<instance_name>][:port]` | Starting with SQL Server 2019 (15.x) | SQL authentication only |
| Oracle | `oracle` | `<server_name>[:port]` | Starting with SQL Server 2019 (15.x) | Basic authentication only |
| Teradata | `teradata` | `<server_name>[:port]` | Starting with SQL Server 2019 (15.x) | Basic authentication only |
| MongoDB or Cosmos DB API for MongoDB | `mongodb` | `<server_name>[:port]` | Starting with SQL Server 2019 (15.x) | Basic authentication only |
| Generic ODBC | `odbc` | `<server_name>[:port]` | Starting with SQL Server 2019 (15.x) - Windows only | Basic authentication only |
| Bulk Operations | `https` | `<storage_account>.blob.core.windows.net/<container>` | Starting with SQL Server 2017 (14.x) | Shared access signature (SAS) |
| S3-compatible object storage | `s3` | - S3-compatible: `s3://<server_name>:<port>/`<br />- AWS S3: `s3://<bucket_name>.S3.amazonaws.com[:port]/<folder>`<br />or `s3://s3.amazonaws.com[:port]/<bucket_name>/<folder>` | Starting with SQL Server 2022 (16.x) | Basic or pass-through (STS) <sup>2</sup> |

<sup>1</sup> Requires SQL Server 2025 (17.x) instance enabled by Azure Arc. For details, review [Connect to Azure Storage with managed identity from PolyBase](<../managed_identity.md>).

<sup>2</sup> Must be a [database scoped credential](<../../Security/create_database_scoped_credential_transact_sq/_index.md>), where the `IDENTITY` is hard-coded to `IDENTITY = 'S3 Access Key'` and the `SECRET` argument is in the format `= '<AccessKeyID>:<SecretKeyID>'` or use pass-through (STS) authorization. For more information, see [Configure PolyBase to access external data in S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>).

Location path:

| Location path | Description |
| --- | --- |
| `port` | The port that the external data source is listening on. Optional in many cases, depending on network configuration. |
| `<container_name>` | The container of the storage account holding the data. Root containers are read-only, data can't be written back to the container. |
| `<storage_account>` | The storage account name of the Azure resource. |
| `<server_name>` | The host name. |
| `<instance_name>` | The name of the SQL Server named instance. Used if you have SQL Server Browser Service running on the target instance. |
| `<ip_address>:<port>` <sup>1</sup> | For S3-compatible object storage only, the endpoint and port used to connect to the S3-compatible storage. |
| `<bucket_name>` <sup>1</sup> | For S3-compatible object storage only, specific to the storage platform. |
| `<region>` <sup>1</sup> | For S3-compatible object storage only, specific to the storage platform. |
| `<folder>` | Part of the storage path within the storage URL. |

<sup>1</sup> SQL Server 2022 (16.x) and later versions.

Additional notes and guidance when setting the location:

- The SQL Server Database Engine doesn't verify the existence of the external data source when the object is created. To validate, create an external table using the external data source.

- You can use the `sqlserver` connector to connect SQL Server 2019 (15.x) to another SQL Server or to Azure SQL Database.

- Specify the `Driver={<Name of Driver>}` when connecting via `ODBC`.

- The Hierarchical Namespace option for Azure Storage Accounts(V2) using the prefix `adls` is supported via Azure Data Lake Storage Gen2 in SQL Server 2022 (16.x) and later versions.

- SQL Server support for HDFS Cloudera (CDP) and Hortonworks (HDP) external data sources are retired and not included in SQL Server 2022 (16.x) and later versions. There's no need to use the `TYPE` argument in SQL Server 2025 (17.x).

- For more information on S3-compatible object storage and PolyBase in SQL Server 2022 (16.x) and later versions, see [Configure PolyBase to access external data in S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>). For an example of querying a parquet file within S3-compatible object storage, see [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>).

In SQL Server 2022 (16.x) and later versions:

- the prefix used for Azure Storage Account (v2) changed from `wasb[s]` to `abs`
- the prefix used for Azure Data Lake Storage Gen2 changed from `abfs[s]` to `adls`

- For an example using PolyBase to virtualize a CSV file in Azure Storage, see [Virtualize CSV file with PolyBase](<../virtualize_csv.md>).

- For an example using PolyBase to virtualize a delta table in ADLS Gen2, see [Virtualize delta table with PolyBase](<../virtualize_delta.md>).

- SQL Server 2022 (16.x) and later versions fully support two URL formats for both Azure Storage Account v2 (`abs`) and Azure Data Lake Gen2 (`adls`).

  - The `LOCATION` path can use the formats: `<container>@<storage_account_name>..` (recommended) or `<storage_account_name>../<container>`. For example:

    - Azure Storage Account v2: `abs://<container>@<storage_account_name>.blob.core.windows.net` (recommended) or `abs://<storage_account_name>.blob.core.windows.net/<container>`.

- Azure Data Lake Gen2 supports: `adls://<container>@<storage_account_name>.blob.core.windows.net` (recommended) or `adls://<storage_account_name>.dfs.core.windows.net/<container>`.

#### CONNECTION_OPTIONS = *key_value_pair*

**Applies to**: SQL Server 2019 (15.x) and later versions.

Specifies additional options when connecting over `ODBC` to an external data source. To use multiple connection options, separate them by a semi-colon.

Applies to generic `ODBC` connections, as well as built-in `ODBC` connectors for SQL Server, Oracle, Teradata, MongoDB, and Azure Cosmos DB API for MongoDB.

The `key_value_pair` is the keyword and the value for a specific connection option. The available keywords and values depend on the external data source type. The name of the driver is required as a minimum, but there are other options such as `APP='<your_application_name>'` or `ApplicationIntent= ReadOnly|ReadWrite` that are also useful to set and can assist with troubleshooting.

Possible key value pairs are specific to the driver. For more information for each provider, see [CREATE EXTERNAL DATA SOURCE (Transact-SQL) CONNECTION_OPTIONS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-connection-options).

Starting in SQL Server 2022 (16.x) Cumulative Update 2, additional keywords were introduced to support Oracle TNS files:

- The keyword `TNSNamesFile` specifies the filepath to the `tnsnames.ora` file located on the Oracle server.
- The keyword `ServerName` specifies the alias used inside the `tnsnames.ora` that will be used to replace the host name and the port.

**Encryption options in SQL Server 2025 (17.x)**

Starting in SQL Server 2025 (17.x), when using `sqlserver` as the data source, the Microsoft ODBC Driver version 18 for SQL Server is the default driver. The `Encryption` option is required (`Yes`, `No`, or `Strict`), and `TrustServerCertificate` is available (`Yes` or `No`). If `Encryption` isn't specified, the default behavior is `Encrypt=Yes;TrustServerCertificate=No;`, and requires a server certificate.

To connect using the TDS 8.0 protocol, the strict mode (`Encrypt=Strict`) has been added. In this mode, a trusted server certificate is required to be installed and is always verified (TrustServerCertificate is ignored). A new keyword, `HostnameInCertificate`, can be used to specify the expected hostname found in the certificate if it differs from the specified server. `HostnameInCertificate` is usable in all encryption modes and is also applicable if the server-side **Force Encryption** option is enabled, which will cause the driver to verify the certificate in **Optional** or **Mandatory** modes unless disabled using `TrustServerCertificate`.

For more information about `Encryption` options, server certificates, and `TrustServerCertificate`, see [Features of the Microsoft ODBC Driver for SQL Server on Windows](https://learn.microsoft.com/en-us/sql/connect/odbc/windows/features-of-the-microsoft-odbc-driver-for-sql-server-on-windows).

You should always use the latest driver. However, SQL Server 2025 (17.x) also supports Microsoft ODBC Driver version 17 for SQL Server for backward compatibility. For more information on how to change the driver version used by PolyBase, see [Change the SQL Server driver version for PolyBase](<../polybase_change_odbc_driver.md>).

#### PUSHDOWN = ON | OFF

**Applies to**: SQL Server 2019 (15.x) and later versions.

States whether computation can be pushed down to the external data source. Enabled by default.

`PUSHDOWN` is supported when connecting to SQL Server, Oracle, Teradata, MongoDB, the Azure Cosmos DB API for MongoDB, or ODBC at the external data source level.

Enabling or disabling push-down at the query level is achieved through a [hint](<../polybase_pushdown_computation/04_Pushdown_for_parquet_files.md#force-pushdown>).

#### CREDENTIAL = *credential_name*

Specifies a database-scoped credential for authenticating to the external data source.

Additional notes and guidance when creating a credential:

- `CREDENTIAL` is only required if the data has been secured. `CREDENTIAL` isn't required for data sets that allow anonymous access.

- When accessing Azure Storage Account (V2) or Azure Data Lake Storage Gen2, the `IDENTITY` must be `SHARED ACCESS SIGNATURE`.

- For an example, see [Create an external data source to execute bulk operations and retrieve data from Azure Storage into SQL Database](#g-create-external-data-source-to-access-data-in-azure-data-lake-gen2).

There are multiple ways to create a shared access signature:

- You can create a SAS token by navigating to the **Azure portal** > **\<Your_Storage_Account>** > **Shared access signature** > **Configure permissions** > **Generate SAS and connection string**. For more information, see [Generate a shared access signature](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal#generate-a-shared-access-signature).

- You can [create and configure a SAS with Azure Storage Explorer](https://learn.microsoft.com/en-us/azure/vs-azure-tools-storage-explorer-blobs#get-the-sas-for-a-blob-container).

- You can create a SAS token programmatically via PowerShell, Azure CLI, .NET, and REST API. For more information, see [Grant limited access to Azure Storage resources using shared access signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json).

- The SAS token should be configured as follows:

  - When a SAS token is generated, it includes a question mark ('?') at the beginning of the token. Exclude the leading `?` when configured as the `SECRET`.

  - Use a valid expiration period (all dates are in UTC time).

- Grant at least read permission on the file that should be loaded (for example `srt=o&sp=r`). Multiple shared access signatures can be created for different use cases. Permissions should be granted as follows:

  | Action | Permission |
  | --- | --- |
  | Read data from a file | Read |
  | Read data from multiple files and subfolders | Read and List |
  | Use Create External Table as Select (CETAS) | Read, Create, List and Write |

- For Azure Blob Storage and Azure Data Lake Gen 2:

  - Allowed services: `Blob` must be selected to generate the SAS token

- Allowed resource types: `Container` and `Object` must be selected to generate the SAS token

For an example of using a `CREDENTIAL` with S3-compatible object storage and PolyBase, see [Configure PolyBase to access external data in S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>).

To create a database scoped credential, see [CREATE DATABASE SCOPED CREDENTIAL](<../../Security/create_database_scoped_credential_transact_sq/_index.md>).
