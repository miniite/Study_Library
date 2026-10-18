---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql/12_Index_statistics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL) - Index statistics

[← Data compression](<11_Data_compression.md>) · [Examples: All versions. Uses the AdventureWorks database →](<13_Examples_All_versions_Uses_the_Adv.md>) · section 12/16 of [CREATE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/16)** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a rowstore index is created, the Database Engine also creates [statistics](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>) on the key columns of the index. The name of the statistics object in the [sys.stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-stats-transact-sql) catalog view matches the name of the index. For a non-partitioned index, the statistics are built using a full scan of the data. For a partitioned index, statistics are build using the default sampling algorithm.

When a columnstore index is created, the Database Engine creates a statistics object in [sys.stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-stats-transact-sql) as well. This statistics object doesn't contain statistics data such as the histogram and the density vector. It is used when creating a database clone by scripting the database. At that time, the `DBCC SHOW_STATISTICS` and `UPDATE STATISTICS ... WITH STATS_STREAM` commands are used to obtain columnstore metadata such as segment, dictionary, and delta store size and add it to the statistics on the columnstore index. This metadata is obtained dynamically at query compilation time for a regular database, but is provided by the statistics object for a database clone. The [UPDATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/update-statistics-transact-sql) command isn't supported for the statistics object on a columnstore index in any other scenario.

## Permissions

Requires the `ALTER` permission on the table or view or membership in the `db_ddladmin` fixed database role.

## Limitations and restrictions

In Azure Synapse Analytics, you can't create:

- A clustered or nonclustered rowstore index on a data warehouse table when a columnstore index already exists. This behavior is different from SMP SQL Server which allows both rowstore and columnstore indexes to co-exist on the same table.
- You can't create an index on a view.

## Metadata

To view information on existing indexes, you can query the [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) catalog view.

## Version notes

- Azure SQL Database and SQL database in Microsoft Fabric don't support filegroups other than `PRIMARY`.
- Azure SQL Database, SQL database in Microsoft Fabric, and Azure SQL Managed Instance don't support `FILESTREAM` options.
- Columnstore indexes aren't available before SQL Server 2012 (11.x).
- Resumable index operations are available starting with SQL Server 2017 (14.x), in Azure SQL Database, SQL database in Microsoft Fabric, and in Azure SQL Managed Instance.
