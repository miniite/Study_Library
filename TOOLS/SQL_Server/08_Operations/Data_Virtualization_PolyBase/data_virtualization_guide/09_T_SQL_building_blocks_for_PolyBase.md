---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/09_T_SQL_building_blocks_for_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - T-SQL building blocks for PolyBase - Remote data access with OPENROWSET and external tables

[← T-SQL building blocks for PolyBase - When do you need CREATE MASTER KEY?](<08_T_SQL_building_blocks_for_PolyBase.md>) · [T-SQL building blocks for PolyBase - When to use OPENROWSET vs. external tables →](<10_T_SQL_building_blocks_for_PolyBase.md>) · section 9/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server offers three distinct approaches to query remote data. You can choose the right approach when you understand the differences in syntax, authentication, and architecture.

| Approach | Syntax | Connects to | Authentication | PolyBase services | Platforms |
| --- | --- | --- | --- | --- | --- |
| **OLE DB queries** | `OPENROWSET(provider, connection, query)` | Any OLE DB source via MSOLEDBSQL, SQLOLEDB, or other providers | SQL authentication, Windows authentication, Microsoft Entra ID (MSOLEDBSQL) | No | SQL Server (all supported versions) |
| **File queries in SQL Server 2022 (16.x) and SQL Server 2019 (15.x)** | `OPENROWSET(BULK ...)` | Files on local disk, network, or cloud (Azure Blob, ADLS, S3, OneLake) | SAS token, access key, Managed Identity, Microsoft Entra ID | Yes for cloud <sup>1</sup>; No for local | SQL Server 2022 (16.x) and SQL Server 2019 (15.x) |
| **File queries in SQL Server 2025 (17.x) and later versions** | `OPENROWSET(BULK ...)` | Files on local disk, network, or cloud (Azure Blob, ADLS, S3, OneLake) | SAS token, access key, Managed Identity, Microsoft Entra ID | No | SQL Server 2022 (16.x) and later versions, Azure SQL Database, Azure SQL Managed Instance, SQL database in Fabric |
| **PolyBase connectors** | `CREATE EXTERNAL TABLE` with `CREATE EXTERNAL DATA SOURCE` using `sqlserver://`, `oracle://`, `teradata://`, `mongodb://`, `odbc://` | Remote SQL Server, Oracle, Teradata, MongoDB, ODBC sources | SQL authentication only | Yes | SQL Server 2019 (15.x) and later versions (Windows); SQL Server 2025 (17.x) and later versions (Linux) |

<sup>1</sup> For cloud file access in SQL Server 2022 (16.x), the PolyBase feature must be installed.

- OLE DB queries use `OPENROWSET(provider, connection, query)` to connect to any OLE DB source through MSOLEDBSQL, SQLOLEDB, or another provider on all supported versions of SQL Server. They support SQL authentication, Windows authentication, and Microsoft Entra ID with MSOLEDBSQL, and they don't require PolyBase services to be installed.
- File queries use `OPENROWSET(BULK ...)` to read files on local disk, network shares, or cloud storage such as Azure Blob Storage, ADLS, S3, or OneLake by using a SAS token, access key, Managed Identity, or Microsoft Entra ID. They're supported for local and network files in SQL Server 2005 and later versions, for cloud files in SQL Server 2022 (16.x) and later versions, and in Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric. File queries don't require PolyBase services for local files or for cloud files in SQL Server 2022 (16.x) and later versions.
- PolyBase connectors use `CREATE EXTERNAL TABLE` with `CREATE EXTERNAL DATA SOURCE` and the `sqlserver://`, `oracle://`, `teradata://`, `mongodb://`, or `odbc://` location to connect to remote SQL Server, Oracle, Teradata, MongoDB, or ODBC sources. They require SQL authentication and PolyBase services in SQL Server 2019 (15.x) and later versions on Windows and SQL Server 2025 (17.x) and later versions on Linux. For more information, see [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<../create_external_data_source_transact_sql/_index.md>).

#### When to use each approach

Use **OLE DB OPENROWSET** for:

- Use OLE DB `OPENROWSET` for quick, one-time ad hoc queries without creating persistent objects.
- Use OLE DB `OPENROWSET` for Microsoft Entra ID or Managed Identity authentication through MSOLEDBSQL.
- Use OLE DB `OPENROWSET` to avoid PolyBase service dependencies.
- Use OLE DB `OPENROWSET` to connect to any data source that has an OLE DB provider.

Use **File OPENROWSET(BULK)** for:

- Use file `OPENROWSET(BULK ...)` for ad hoc file exploration and schema discovery.
- Use file `OPENROWSET(BULK ...)` for quick transformations and previews before you commit to a table definition.
- Use file `OPENROWSET(BULK ...)` for flexible inline column transformations such as casting, filtering, and computed columns.
- Use file `OPENROWSET(BULK ...)` for data that doesn't change frequently and doesn't need persistent metadata.

Use **PolyBase connectors with CREATE EXTERNAL TABLE** for:

- Use PolyBase connectors with `CREATE EXTERNAL TABLE` for persistent, reusable table definitions that multiple users or applications access.
- Use PolyBase connectors with `CREATE EXTERNAL TABLE` for production workloads that require statistics and query plan optimization.
- Use PolyBase connectors with `CREATE EXTERNAL TABLE` for pushdown computation to remote sources such as Oracle and SQL Server.
- Use PolyBase connectors with `CREATE EXTERNAL TABLE` for shared governance and security; after the table is created, users need only `SELECT` permission.
- Use PolyBase connectors with `CREATE EXTERNAL TABLE` when SQL authentication is available to the remote source.

#### OPENROWSET (OLE DB) - ad hoc remote queries (no PolyBase services required)

The OLE DB form of `OPENROWSET` connects to a remote data source through an OLE DB provider, executes a pass-through query, and returns the results as a rowset. It's a one-time, ad hoc alternative to a linked server. No persistent metadata is created. This syntax doesn't require PolyBase services, and doesn't support cloud files or external data sources.

This example query connects to a remote SQL Server via OLE DB (not PolyBase).

```sql
SELECT *
FROM OPENROWSET (
    'MSOLEDBSQL',
    'Server=remote-server;Database=AdventureWorks;Trusted_Connection=yes;',
    'SELECT TOP 10 * FROM AdventureWorks.Sales.SalesOrderHeader'
);
```

#### OPENROWSET(BULK) - file-based queries (PolyBase)

The `BULK` form of `OPENROWSET` reads data directly from files. On SQL Server 2019 (15.x) and earlier versions, it reads from local or UNC file paths and requires a format file. In SQL Server 2022 (16.x) and later versions, you can read from *cloud storage* using the `DATA_SOURCE` and `FORMAT` parameters. This approach is the PolyBase-integrated version used for data virtualization.

In the context of PolyBase and data virtualization, when this guide refers to `OPENROWSET` it means the `OPENROWSET(BULK ...)` syntax with a `FORMAT` clause for querying external files.

**Examples**:

This example query reads a Parquet file from Azure Blob Storage (SQL Server 2022 and later versions).

```sql
SELECT TOP 10 *
FROM OPENROWSET (
    BULK 'data/sales/*.parquet',
    DATA_SOURCE = 'MyAzureStorage',
    FORMAT = 'PARQUET'
) AS [result];
```

This example query reads a Parquet file with an inline path (Azure SQL Database, Azure SQL Managed Instance).

```sql
SELECT TOP 10 *
FROM OPENROWSET (
    BULK 'abs://mycontainer@mystorageaccount.blob.core.windows.net/data/sales/*.parquet',
    FORMAT = 'PARQUET'
) AS [result];
```
