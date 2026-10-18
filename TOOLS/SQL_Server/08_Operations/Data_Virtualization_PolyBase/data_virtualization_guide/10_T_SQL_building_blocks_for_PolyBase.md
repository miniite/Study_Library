---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/10_T_SQL_building_blocks_for_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - T-SQL building blocks for PolyBase - When to use OPENROWSET vs. external tables

[← T-SQL building blocks for PolyBase - Remote data access with OPENROWSET and external tables](<09_T_SQL_building_blocks_for_PolyBase.md>) · [T-SQL building blocks for PolyBase - BULK INSERT vs. OPENROWSET(BULK): Which one should I use? →](<11_T_SQL_building_blocks_for_PolyBase.md>) · section 10/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both `OPENROWSET(BULK ...)` and external tables let you query external data with T-SQL, but they're designed for different use cases. The following table summarizes the key differences to help you decide which approach fits your scenario.

| Capability | `OPENROWSET(BULK ...)` | External table |
| --- | --- | --- |
| **Purpose** | Ad hoc exploration and one-off queries | Persistent, reusable table definition |
| **Metadata stored in database** | No. Nothing is saved after the query runs | Yes. The table definition, data source, and file format are stored as database objects |
| **Schema definition** | Inferred automatically from the file (Parquet) or specified inline with a `WITH` clause | Defined explicitly in the `CREATE EXTERNAL TABLE` statement |
| **Permissions** | Requires `ADMINISTER BULK OPERATIONS` or `ADMINISTER DATABASE BULK OPERATIONS` | Once created, standard `SELECT` permission on the table is sufficient |
| **Computed columns** | Yes. Add expressions and computed columns in the `SELECT` list; metadata functions like `filename()` and `filepath()` are only available here. | No. Fixed column list; perform transformations in a view or in the query that reads the external table |
| **Statistics** | Azure SQL Managed Instance: manual single-column stats via [sys.sp_create_openrowset_statistics](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-create-openrowset-statistics). See [OPENROWSET manual statistics](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview#openrowset-manual-statistics).<br><br> SQL Server 2022 (16.x) and later versions, Azure SQL Database, SQL database in Fabric: autocreate stats on predicates. Manual `OPENROWSET` statistics aren't supported on SQL Server. | Full `CREATE STATISTICS` support on all platforms, plus autocreate in SQL Server 2022 (16.x) and later versions. See [Create external table manual statistics](<../polybase_performance.md#create-external-table-manual-statistics>). |
| **Pushdown** | Limited support. The engine might push filters down to the file scan but there's no pushdown to remote RDBMS sources | Yes. Supports pushdown computation for RDBMS connectors (SQL Server, Oracle, Teradata, MongoDB) |
| **Best for** | Data exploration, schema discovery, prototyping queries, one-time data loads, flexible transformations | Production workloads, repeated queries, shared access across users, dashboards, and reporting |

- `OPENROWSET(BULK ...)` is best for ad hoc exploration and one-off queries, while an external table is better for persistent, reusable table definitions.
- `OPENROWSET(BULK ...)` does not store metadata in the database after the query runs, while an external table stores the table definition, data source, and file format as database objects.
- `OPENROWSET(BULK ...)` infers the schema automatically from a Parquet file or defines the schema inline with a `WITH` clause, while an external table defines the schema explicitly in the `CREATE EXTERNAL TABLE` statement.
- `OPENROWSET(BULK ...)` requires `ADMINISTER BULK OPERATIONS` or `ADMINISTER DATABASE BULK OPERATIONS`, while an external table can be queried by users who only need standard `SELECT` permission once the table exists.
- `OPENROWSET(BULK ...)` supports computed columns in the query and metadata functions like `filename()` and `filepath()`, while an external table has a fixed column list and requires transformations in a view or in the query that reads the external table.
- `OPENROWSET(BULK ...)` has limited statistics support: Azure SQL Managed Instance can use `sys.sp_create_openrowset_statistics` for single-column statistics, but SQL Server 2022 (16.x) and later versions, Azure SQL Database, and SQL database in Fabric automatically create statistics on predicates. Manual `OPENROWSET` statistics aren't supported on SQL Server, Azure SQL Database, and SQL database in Fabric. An external table supports full `CREATE STATISTICS` capability on all platforms plus automatic statistics in SQL Server 2022 (16.x) and later versions, Azure SQL Database, and SQL database in Fabric. See [OPENROWSET manual statistics](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview#openrowset-manual-statistics) and [Create external table manual statistics](<../polybase_performance.md#create-external-table-manual-statistics>).
- `OPENROWSET(BULK ...)` has limited pushdown and no pushdown to remote RDBMS sources, while an external table supports pushdown computation for RDBMS connectors.
- `OPENROWSET(BULK ...)` is best for data exploration, schema discovery, prototyping, one-time loads, and flexible transformations, while an external table is best for production workloads, repeated queries, shared access, dashboards, and reporting.

#### Use OPENROWSET when you need flexibility

Use `OPENROWSET` to explore a file, test different schemas, or add computed columns and transformations without creating any persistent objects. For example, you can extract the file path as a column, cast data types inline, or filter on computed expressions in a single query.

This example query includes computed columns and transformations:

```sql
SELECT result.filename() AS [FileName],
       result.filepath(1) AS [Year],
       result.filepath(2) AS [Month],
       CAST (OrderDate AS DATE) AS OrderDate,
       Amount,
       OrderDate
FROM OPENROWSET (
    BULK 'abs://mycontainer@mystorageaccount.blob.core.windows.net/data/sales/*/*/*/*.parquet',
    FORMAT = 'PARQUET'
) AS result
WHERE result.filepath(1) = '2025';
```

> **Tip**
> The `filepath()` and `filename()` functions are available in Azure SQL Database, Azure SQL Managed Instance, and SQL Server 2022 (16.x) and later versions. They let you filter on parts of the file path (partition elimination) and expose the source file name as a column, which isn't directly possible with external tables.

#### Use external tables when you need persistence and governance

Use external tables when multiple users or applications need to query the same external data repeatedly. You define the schema, data source, and credentials once and store them in the database. Consumers only need `SELECT` permission on the table.

External tables also support *statistics*, which the query optimizer uses to build better execution plans. You can create statistics manually or let the engine create them automatically (SQL Server 2022 (16.x) and later versions).

This example query creates statistics on an external table for better query plans.

```sql
CREATE STATISTICS Stats_OrderDate
ON dbo.SalesExternal(OrderDate)
WITH FULLSCAN;
```

For more information on statistics for both approaches, see [PolyBase performance considerations - Statistics](<../polybase_performance.md#statistics>).
