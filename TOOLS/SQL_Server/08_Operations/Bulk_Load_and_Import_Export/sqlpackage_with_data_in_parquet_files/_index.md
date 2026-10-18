---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SqlPackage with data in Parquet files (preview)

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files)

<!-- explainer:start -->
> **From Microsoft Learn** - Tips for using SqlPackage with data stored in Azure Blob Storage
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article covers SqlPackage support for interacting with data stored in Azure Blob Storage that is in Parquet format. 

With [extract](#extract-export-data), the database schema (`.dacpac` file) is written to the local client running SqlPackage and the data is written to Azure Blob Storage in Parquet format. The data is stored in individual folders named with two-part table names. [CREATE EXTERNAL TABLE AS SELECT (CETAS)](<../../Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/_index.md>) is used to write the files in Azure Blob Storage.

With [publish](#publish-import-data), the database schema (`.dacpac` file) is read from the local client running SqlPackage and the data is read from or written to Azure Blob Storage in Parquet format.

For SQL Server 2022 and Azure SQL Managed Instance, preview support for [extract](#extract-export-data) and [publish](#publish-import-data) with data in Parquet files in Azure Blob Storage is available in SqlPackage 162.1.176 and higher. For Azure SQL Database, preview support for [publish](#publish-import-data) is available in SqlPackage 170.1.61 and higher. SQL Server 2019 and earlier isn't supported. The [import](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-import) and [export](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-export) actions continue to be available for SQL Server, Azure SQL Managed Instance, and Azure SQL Database. Support for Parquet files in Azure Blob Storage continues to be generally available for [Azure Synapse Analytics](<../sqlpackage_for_azure_synapse_analytics.md>).

In SQL databases hosted in Azure, the extract/publish operations with Parquet files offer improved performance over import/export operations with `.bacpac` files in many scenarios.

## Sections (read in order)

1. [Extract (export data)](<01_Extract_export_data.md>)
2. [Publish (import data)](<02_Publish_import_data.md>)
3. [Limitations](<03_Limitations.md>)
