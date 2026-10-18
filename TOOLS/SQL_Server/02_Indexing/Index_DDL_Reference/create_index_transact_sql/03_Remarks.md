---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql/03_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL) - Remarks

[← Arguments](<02_Arguments.md>) · [Partitioned indexes →](<04_Partitioned_indexes.md>) · section 3/16 of [CREATE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When creating the query plan for the `CREATE INDEX` statement, the query optimizer might choose to scan another index instead of performing a table scan. The sort operation might be eliminated in some situations. On multiprocessor computers, `CREATE INDEX` can use parallelism for the scan and sort operations associated with creating the index, in the same way that other queries do. For more information, see [Configure parallel index operations](<../../Index_Maintenance/configure_parallel_index_operations.md>).

The `CREATE INDEX` operation might be minimally logged if the database recovery model is set to either bulk-logged or simple.

Indexes can be created on a temporary table. When the table is dropped or goes out of scope, the indexes are dropped.

A clustered index is built on a table variable when a primary key constraint is added. Similarly, a nonclustered index is built on a table variable when a unique constraint is added. When the table variable goes out of scope, the indexes are dropped.

Indexes support extended properties.

`CREATE INDEX` is not supported in Microsoft Fabric.

## Clustered indexes

Creating a clustered index on a table (heap) or dropping and re-creating an existing clustered index requires additional workspace to be available in the database to accommodate data sorting and a temporary copy of the original table or existing clustered index data. For more information about clustered indexes, see [Create clustered indexes](<../../Clustered_Indexes/create_clustered_indexes.md>) and the [SQL Server index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

## Nonclustered indexes

Starting with SQL Server 2016 (13.x), in Azure SQL Database, SQL database in Microsoft Fabric, and in Azure SQL Managed Instance, you can create a nonclustered index on a table stored as a clustered columnstore index. If you first create a nonclustered index on a table stored as a heap or clustered index, the index persists if you later convert the table to a clustered columnstore index. It is also not necessary to drop the nonclustered index when you rebuild the clustered columnstore index.

The `FILESTREAM_ON` option isn't valid when you create a nonclustered index on a table stored as a clustered columnstore index.

## Unique indexes

When a unique index exists, the Database Engine checks for duplicate values each time data is added or modified. Operations that would generate duplicate key values are rolled back, and the Database Engine returns an error message. This is true even if the data addition or modification operation changes many rows but causes only one duplicate. If an attempt is made to insert rows when there is a unique index with the `IGNORE_DUP_KEY` option set to `ON`, the rows violating the unique index are ignored.
