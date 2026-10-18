---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/08_When_to_update_statistics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - When to update statistics

[← When to create statistics](<07_When_to_create_statistics.md>) · [Determine which statistics the Query Optimizer used →](<09_Determine_which_statistics_the_Que.md>) · section 8/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Query Optimizer determines when statistics might be out-of-date and then updates them when needed for a query plan. In some cases, you can improve the query plan and therefore improve query performance by updating statistics more frequently than when [AUTO_UPDATE_STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#auto_update_statistics) is `ON`. You can update statistics by using the `UPDATE STATISTICS` statement or the stored procedure `sp_updatestats`.

Updating statistics ensures that queries compile with up-to-date statistics. Updating statistics through any process can cause query plans to recompile automatically. Don't manually update statistics too frequently because there's a performance tradeoff between improving query plans and the time it takes to recompile queries. The specific tradeoffs depend on your application.

When you update statistics by using `UPDATE STATISTICS` or `sp_updatestats`, keep `AUTO_UPDATE_STATISTICS` set to `ON` so that the Query Optimizer routinely updates statistics.

- For more information about how to update statistics on a column, an index, a table, or an indexed view, see [UPDATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/update-statistics-transact-sql).
- For information about how to update statistics for all user-defined and internal tables in the database, see the stored procedure [sp_updatestats](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-updatestats-transact-sql).

- For more information on the thresholds for automatic statistics updates, see [AUTO_UPDATE_STATISTICS Option](#auto_update_statistics-option).

When you set `AUTO_UPDATE_STATISTICS` to `OFF`, plan recompilation can still occur for various other reasons, but it doesn't occur automatically due to out-of-date statistics updates. When you set `AUTO_UPDATE_STATISTICS` to `OFF`, statistics updates only occur through other manually scheduled processes, such as maintenance plans. Setting `AUTO_UPDATE_STATISTICS` to `OFF` can therefore cause suboptimal query plans and degraded query performance.

<a id="detecting-out-of-date-statistics"></a>

### Detect out-of-date statistics

To determine when statistics were last updated, use the [sys.dm_db_stats_properties](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-stats-properties-transact-sql) or [STATS_DATE](https://learn.microsoft.com/en-us/sql/t-sql/functions/stats-date-transact-sql) functions.

Consider updating statistics for the following conditions:

- Query execution times are slow.
- Insert operations occur on ascending or descending key columns.
- After maintenance operations.

For examples of updating statistics manually, see [UPDATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/update-statistics-transact-sql).

### Query execution times are slow

If query response times are slow or unpredictable, ensure that queries have up-to-date statistics before performing additional troubleshooting steps.

### Insert operations occur on ascending or descending key columns

Statistics on ascending or descending key columns, such as IDENTITY or real-time timestamp columns, might require more frequent statistics updates than the Query Optimizer performs. Insert operations append new values to ascending or descending columns. The number of rows added might be too small to trigger a statistics update. If statistics aren't up-to-date and queries select from the most recently added rows, the current statistics don't have cardinality estimates for these new values. This condition can result in inaccurate cardinality estimates and slow query performance.

For example, a query that selects from the most recent sales order dates has inaccurate cardinality estimates if the statistics aren't updated to include cardinality estimates for the most recent sales order dates.

### After maintenance operations

Consider updating statistics after performing maintenance procedures that change the distribution of data, such as truncating a table or performing a bulk insert of a large percentage of the rows. Proactively updating statistics can avoid future delays in query processing while queries wait for automatic statistics updates.

Operations such as rebuilding, defragmenting, or reorganizing an index don't change the distribution of data. Therefore, you don't need to update statistics after performing [ALTER INDEX REBUILD](<../../../02_Indexing/Index_DDL_Reference/alter_index_transact_sql/_index.md>), [DBCC DBREINDEX](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-dbreindex-transact-sql), [DBCC INDEXDEFRAG](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-indexdefrag-transact-sql), or [ALTER INDEX REORGANIZE](<../../../02_Indexing/Index_DDL_Reference/alter_index_transact_sql/_index.md>) operations. The Query Optimizer updates statistics when you rebuild an index on a table or view with `ALTER INDEX REBUILD` or `DBCC DBREINDEX`, however this statistics update is a byproduct of re-creating the index. The Query Optimizer doesn't update statistics after `DBCC INDEXDEFRAG` or `ALTER INDEX REORGANIZE` operations.

> **Tip**
> Starting with SQL Server 2016 (13.x) SP1 CU4, use the PERSIST_SAMPLE_PERCENT option of [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql) or [UPDATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/update-statistics-transact-sql) to set and retain a specific sampling percentage for subsequent statistic updates that don't explicitly specify a sampling percentage.

### Automatic index and statistics management

Use smart solutions such as [Adaptive Index Defrag](https://github.com/Microsoft/tigertoolbox/tree/master/AdaptiveIndexDefrag) to automatically manage index defragmentation and statistics updates for one or more databases. This procedure automatically chooses whether to rebuild or reorganize an index according to its fragmentation level, among other parameters, and updates statistics with a linear threshold.

<a id="DetermineStatisticsUsed"></a>
