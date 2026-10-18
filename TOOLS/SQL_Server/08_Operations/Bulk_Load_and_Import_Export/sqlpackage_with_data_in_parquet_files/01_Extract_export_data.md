---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files/01_Extract_export_data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SqlPackage with data in Parquet files (preview) - Extract (export data)

[← overview](<_index.md>) · [Publish (import data) →](<02_Publish_import_data.md>) · section 1/3 of [SqlPackage with data in Parquet files (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Tips for using SqlPackage with data stored in Azure Blob Storage
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To export data from a database to Azure Blob Storage, the SqlPackage [extract](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract) action is used with following properties:

- `/p:AzureStorageBlobEndpoint`
- `/p:AzureStorageContainer`
- `/p:AzureSharedAccessSignatureToken` or `/p:AzureStorageKey` (not supported for use with SQL Server)

![Screenshot of Summary of data extract from a database with a .dacpac file written to a SqlPackage environment and the table data written to Azure Blob Storage in parquet files.](<../../../_media/data_extract_46d9fa.png>)

Access for the database to access the blob storage container is authorized via a storage account key. The database schema (.dacpac file) is written to the local client running SqlPackage and the data is written to Azure Blob Storage in Parquet format.

The parameter `/p:AzureStorageRootPath` is optional, which sets the storage root path within the container. Without this property, the path defaults to `servername/databasename/timestamp/`. Data is stored in individual folders named with two-part table names. The number of files created per table depends upon the MAXDOP and available SQL cores at the time of the export.

Finally, the property `/p:TableData` specifies which tables have their data exported. Specify the table name with or without the brackets surrounding the name parts in the format schema_name.table_identifier. This property can be specified multiple times to indicate multiple tables.

### Example

The following example extracts a database named `databasename` from a server named `yourserver` to a local file named `databaseschema.dacpac` in the current directory. The data is written to a container named `containername` in a storage account named `storageaccount` using a storage account key named `storageaccountkey`. The data is written to the default path of `servername/databasename/timestamp/` in the container.

```bash
SqlPackage /Action:Extract /SourceServerName:yourserver /SourceDatabaseName:databasename /TargetFile:databaseschema.dacpac /p:AzureStorageBlobEndpoint=https://storageaccount.blob.core.windows.net /p:AzureStorageContainer=containername /p:AzureStorageKey=storageaccountkey
```

See [SqlPackage extract](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract#examples) for more examples of authentication types available.
