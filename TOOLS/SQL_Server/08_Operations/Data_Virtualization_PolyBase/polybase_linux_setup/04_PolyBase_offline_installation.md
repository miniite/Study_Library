---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_linux_setup/04_PolyBase_offline_installation"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Linux - PolyBase offline installation

[← Update PolyBase](<03_Update_PolyBase.md>) · [overview ↑](<_index.md>) · section 4/4 of [Install PolyBase on Linux](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to install SQL Server PolyBase on Linux. PolyBase enables you to run external queries against remote data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: SQL Server 2025 (17.x) and later versions.

In SQL Server 2025 (17.x), PolyBase on Linux supports ODBC data sources and requires .NET components that the package manager typically installs.

Starting with SQL Server 2025 (17.x) Cumulative Update (CU) 4, you can install the required .NET components offline. This method is useful for large-scale deployments and environments without internet access.

You need a machine with internet access to download the .NET runtime and a target SQL Server machine where you install PolyBase.

1. On a machine with internet access, download the supported .NET runtime that PolyBase requires (**.NET 8.0.418**). Extract the package, and copy the extracted files to the target SQL Server machine.

   On the target machine, create the following directory if it doesn't exist: `/opt/mssql-ees-dotnet/`.

   Copy the extracted .NET components to `/opt/mssql-ees-dotnet/`.

1. Install PolyBase.

   If setup can't find the components in the default location (`/opt/mssql-ees-dotnet/`), provide the path when prompted.

1. If you don't provide a path, setup prompts you to download the components.

## Related links

PolyBase on Linux can access the following data sources. Use these links for information on how to create an external table when PolyBase is enabled:

- [SQL Server and Azure SQL](<../polybase_configure_sql_server.md>)
- [Hadoop](<../polybase_configure_hadoop/_index.md>)
- [Azure Blob Storage](<../polybase_configure_azure_blob_storage/_index.md>)
- [Oracle](<../polybase_configure_oracle.md>)
- [Teradata](<../polybase_configure_teradata.md>)
- [MongoDB and Azure Cosmos DB](<../polybase_configure_mongodb.md>)

## Related content

- [CREATE EXTERNAL TABLE (Transact-SQL)](<../create_external_table_transact_sql/_index.md>)
