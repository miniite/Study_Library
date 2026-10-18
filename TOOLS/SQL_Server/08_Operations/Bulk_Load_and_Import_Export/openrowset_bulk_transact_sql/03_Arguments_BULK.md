---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/03_Arguments_BULK"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Arguments - BULK

[← Arguments](<02_Arguments.md>) · [Arguments - File format options →](<04_Arguments_File_format_options.md>) · section 3/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The path or URI of the data files that `OPENROWSET` reads and returns as a row set.

The URI can reference Azure Data Lake storage or Azure Blob storage. The URI of the data file(s) whose data is to be read and returned as row set. 

The supported path formats are:

- `<drive letter>:\<file path>` to access files on local disk
- `\\<network-share\<file path>` to access files on network shares
- `adls://<container>@<storage>.dfs.core.windows.net/<file path>` to access Azure Data Lake Storage
- `abs://<storage>.blob.core.windows.net/<container>/<file path>` to access Azure Blob Storage
- `s3://<ip-address>:<port>/<file path>` to access s3-compatible storage

> **Note**
> This article and the supported URI patterns differ on different platforms. For the URI patterns that are available in Microsoft Fabric Data Warehouse, [select Fabric Data Warehouse in the version dropdown list](<_index.md>).

Beginning with SQL Server 2017 (14.x), the *data_file* can be in Azure Blob Storage. For examples, see [Examples of bulk access to data in Azure Blob Storage](<../examples_of_bulk_access_to_data_in_azure_blob.md>).

- `https://<storage>.blob.core.windows.net/<container>/<file path>` to access Azure Blob Storage or Azure Data Lake Storage
- `https://<storage>.dfs.core.windows.net/<container>/<file path>` to access Azure Data Lake Storage
- `abfss://<container>@<storage>.dfs.core.windows.net/<file path>` to access Azure Data Lake Storage
- `https://onelake.dfs.fabric.microsoft.com/<workspaceId>/<lakehouseId>/Files/<file path>` - to access OneLake in Microsoft Fabric

When accessing data stored in Azure Data Lake Storage Gen2, use the `abfss://<container>@<storage>.dfs.core.windows.net/<file path>` or `https://<storage>.dfs.core.windows.net/<container>/<file path>` URI formats instead of the blob endpoint. Both provide full support for the hierarchical namespace (HNS), which enables directory semantics, optimized file operations, and POSIX-style access control lists (ACLs). 

In contrast, the `blob` endpoint does not expose hierarchical namespace features and treats all paths as flat object keys. This can lead to reduced performance, limited directory behavior, and incompatibility with engines that expect Azure Data Lake Storage Gen2 filesystem semantics.

> **Note**
> This article and the supported URI patterns differ on different platforms. For the URI patterns that are available in SQL Server, Azure SQL Database, and Azure SQL Managed Instance, [select the product in the version dropdown list](<_index.md>).

The URI can include the `*` character to match any sequence of characters, so `OPENROWSET` can pattern-match against the URI. Also, the URI can end with `/**` to enable recursive traversal through all subfolders. In SQL Server, this behavior is available beginning with SQL Server 2022 (16.x).

For example:

```sql
SELECT TOP 10 *
FROM OPENROWSET(
    BULK '<scheme:>//pandemicdatalake.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/*.parquet'
);
```

The following table shows the storage types that the URI can reference:

| Version | On-premises | Azure storage | OneLake in Fabric | S3 | Google Cloud (GCS) |
|---|---|---|---|---|---|
| SQL Server 2017 (14.x), SQL Server 2019 (15.x) | Yes | Yes | No | No | No |
| SQL Server 2022 (16.x) | Yes | Yes | No | Yes | No |
| Azure SQL Database | No | Yes | No | No | No |
| Azure SQL Managed Instance | No | Yes | No | No | No |
| Serverless SQL pool in Azure Synapse Analytics| No | Yes | Yes | No | No |
| Microsoft Fabric Warehouse in Microsoft Fabric and SQL analytics endpoint in Microsoft Fabric | No | Yes | Yes | Yes, using [OneLake in Fabric shortcuts](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts) | Yes, using [OneLake in Fabric shortcuts](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts) |
| SQL database in Microsoft Fabric | No | Yes, using [OneLake in Fabric shortcuts](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts) | Yes | Yes, using [OneLake in Fabric shortcuts](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts) | Yes, using [OneLake in Fabric shortcuts](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts) |

You can use `OPENROWSET(BULK)` to read data directly from files stored in the OneLake in Microsoft Fabric, specifically from the **Files** folder of a Fabric Lakehouse. This capability eliminates the need for external staging accounts (such as ADLS Gen2 or Blob Storage) and enables workspace-governed, SaaS-native ingestion by using Fabric permissions. This functionality supports:

- Reading from `Files` folders in Lakehouses
- Workspace-to-warehouse loads within the same tenant
- Native identity enforcement using Microsoft Entra ID

See the [limitations](<../copy_into_transact_sql/_index.md>) that apply to both `COPY INTO` and `OPENROWSET(BULK)`.

#### DATA_SOURCE 

`DATA_SOURCE` defines the root location of the data file path. It enables you to use relative paths in the `BULK` path. Create the data source with [CREATE EXTERNAL DATA SOURCE](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>).

In addition to the root location, it can define a custom credential to access the files in that location.

For example:

```sql
CREATE EXTERNAL DATA SOURCE root
WITH (LOCATION = '<scheme:>//pandemicdatalake.blob.core.windows.net/public')
GO
SELECT *
FROM OPENROWSET(
    BULK '/curated/covid-19/bing_covid-19_data/latest/*.parquet',
    DATA_SOURCE = 'root'
);
```
