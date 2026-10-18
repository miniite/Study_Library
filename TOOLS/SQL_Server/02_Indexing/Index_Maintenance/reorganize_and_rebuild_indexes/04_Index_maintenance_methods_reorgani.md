---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/04_Index_maintenance_methods_reorgani"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Index maintenance methods: reorganize and rebuild - Rebuild an index

[← Index maintenance methods: reorganize and rebuild - Reorganize an index](<03_Index_maintenance_methods_reorgani.md>) · [Index maintenance methods: reorganize and rebuild - Automatic index and statistics management →](<05_Index_maintenance_methods_reorgani.md>) · section 4/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rebuilding an index drops and re-creates the index. Depending on the type of index and the Database Engine version, a rebuild operation can be done offline or online. An offline index rebuild usually takes less time than an online rebuild, but it holds object-level locks for the duration of the rebuild operation, blocking queries from accessing the table or view.

An online index rebuild doesn't require object-level locks until the end of the operation, when a lock must be held for a short duration to complete the rebuild. Depending on the version of the Database Engine, an online index rebuild can be started as a resumable operation. A resumable index rebuild can be paused, keeping the progress made to that point. A resumable rebuild operation can be resumed after it was paused or interrupted, or aborted if completing the rebuild becomes unnecessary.

For Transact-SQL syntax, see [ALTER INDEX REBUILD](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>). For more information about online index rebuilds, see [Perform index operations online](<../perform_index_operations_online.md>).

> **Note**
> While an index is being rebuilt online, every modification of data in indexed columns must update an additional copy of the index. This can result in a minor performance degradation of data modification statements during online rebuild.
>
> If an online resumable index operation is paused, this performance impact persists until the resumable operation either completes or is aborted. If you don' intend to complete a resumable index operation, abort it instead of pausing it.

> **Tip**
> Depending on available resources and workload patterns, specifying a higher than the default `MAXDOP` value in the [ALTER INDEX REBUILD](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>) statement can shorten the duration of rebuild at the expense of higher CPU utilization.

- For [rowstore indexes](<../../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>), rebuilding removes fragmentation in all levels of the index, and compacts pages based on the specified or current fill factor. When `ALL` is specified, all indexes on the table are dropped and rebuilt in a single operation. When indexes with 128 or more extents are rebuilt, the Database Engine defers page deallocations and acquiring the associated locks until after the rebuild completes. For syntax examples, see [Examples - Rowstore rebuild](<../../Index_DDL_Reference/alter_index_transact_sql/12_Examples_Rowstore_indexes.md#examples-rowstore-indexes>).
- For [columnstore indexes](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>), rebuilding removes fragmentation, moves any delta store rows into columnstore, and physically deletes rows that are marked for deletion. For syntax examples, see [Examples - Columnstore rebuild](<../../Index_DDL_Reference/alter_index_transact_sql/11_Examples_Columnstore_indexes.md#examples-columnstore-indexes>).

  > **Tip**
  > Starting with SQL Server 2016 (13.x), rebuilding the columnstore index is usually not needed since `REORGANIZE` performs the essentials of a rebuild as an online operation.

#### Statistics update during index build

When a rowstore index is created or rebuilt, statistics on the index are created or updated by scanning all rows in the index, which is equivalent to using the `FULLSCAN` clause in the [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql) or [UPDATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/update-statistics-transact-sql) statements.

Statistics update doesn't scan all rows in the following cases:

- When a partitioned index is created or rebuilt.
- When the index creation or rebuild operation is resumable.
- When an automatic or manual update of statistics on the index occurs after the index is created or rebuilt.

In all of these cases, statistics on the index are updated with the default sampling ratio, or with the sampling ratio used in the most recent `UPDATE STATISTICS` statement where the `PERSIST_SAMPLE_PERCENT` argument was set to `ON`.

Statistics aren't updated when an index is reorganized.

#### Use index rebuild to recover from data corruption

Prior to SQL Server 2008 (10.0.x), you could sometimes rebuild a rowstore nonclustered index to correct inconsistencies due to data corruption in the index.

You can still repair such inconsistencies in the nonclustered index by rebuilding a nonclustered index offline. However, you can't repair nonclustered index inconsistencies by rebuilding the index online, because the online rebuild mechanism uses the existing nonclustered index as the basis for the rebuild and thus carries over the inconsistency. Rebuilding the index offline can sometimes force a scan of the clustered index (or heap) and so replace the inconsistent data in the nonclustered index with the data from the clustered index or heap.

To ensure that the clustered index or heap is used as the source of data, drop and recreate the nonclustered index instead of rebuilding it. As with earlier versions, you can recover from inconsistencies by restoring the affected data from a backup. However, you might be able to repair nonclustered index inconsistencies by rebuilding it offline or recreating it. For more information, see [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql).
