---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files/02_Publish_import_data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SqlPackage with data in Parquet files (preview) - Publish (import data)

[← Extract (export data)](<01_Extract_export_data.md>) · [Limitations →](<03_Limitations.md>) · section 2/3 of [SqlPackage with data in Parquet files (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Tips for using SqlPackage with data stored in Azure Blob Storage
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To import data from Parquet files in Azure Blob Storage to a database, the SqlPackage [publish](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-publish) action is used with the following properties:

- `/p:AzureStorageBlobEndpoint`
- `/p:AzureStorageContainer`
- `/p:AzureStorageRootPath`
- `/p:AzureSharedAccessSignatureToken` or `/p:AzureStorageKey` (not supported for use with SQL Server)

Access for publish can be authorized via a storage account key or a shared access signature (SAS) token. The database schema (.dacpac file) is read from the local client running SqlPackage and the data is read from Azure Blob Storage in Parquet format.

### Example

The following example publishes a database named `databasename` to a server named `yourserver` from a local file named `databaseschema.dacpac` in the current directory. The data is read from a container named `containername` in a storage account named `storageaccount` using a storage account key named `storageaccountkey`. The data is read from individual folders per table under the path `yourserver/databasename/10-19-2023_11-09-56/` in the container.

```bash
SqlPackage /Action:Publish /SourceFile:databaseschema.dacpac /TargetServerName:yourserver /TargetDatabaseName:databasename /p:AzureStorageBlobEndpoint=https://storageaccount.blob.core.windows.net /p:AzureStorageContainer=containername  /p:AzureStorageKey=storageaccountkey /p:AzureStorageRootPath="yourserver/databasename/10-19-2023_11-09-56/"
```

See [SqlPackage publish](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-publish#examples) for more examples of authentication types available.
