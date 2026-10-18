---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/overview/03_Get_started"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PolyBase overview - Get started

[← Why use PolyBase?](<02_Why_use_PolyBase.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [PolyBase overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Overview of PolyBase in SQL Server - supported connectors, version enhancements, installation steps, and upgrade guidance for data virtualization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before using PolyBase, you must [install PolyBase on Windows](<../polybase_installation/_index.md>) or [install PolyBase on Linux](<../polybase_linux_setup/_index.md>), and [enable PolyBase in sp_configure](<../polybase_installation/_index.md>) if necessary.

For a tutorial of PolyBase features and capabilities, see [Get started with PolyBase in SQL Server 2022](<../polybase_get_started/_index.md>).

For more tutorials on various external data sources, review:

- [Hadoop](<../polybase_configure_hadoop/_index.md>)
- [Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>)
- [SQL Server](<../polybase_configure_sql_server.md>)
- [Oracle](<../polybase_configure_oracle.md>)
- [Teradata](<../polybase_configure_teradata.md>)
- [MongoDB](<../polybase_configure_mongodb.md>)
- [ODBC generic types](<../polybase_configure_odbc_generic/_index.md>)
- [S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>)
- [CSV file](<../virtualize_csv.md>)
- [Parquet file](<../polybase_virtualize_parquet_file.md>)
- [Delta table](<../virtualize_delta.md>)

### Data virtualization on other platforms

Data virtualization features are also available on other platforms:

- [Use external tables with Synapse SQL](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/develop-tables-external-tables)
- [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview)
- [Data virtualization with Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview)
