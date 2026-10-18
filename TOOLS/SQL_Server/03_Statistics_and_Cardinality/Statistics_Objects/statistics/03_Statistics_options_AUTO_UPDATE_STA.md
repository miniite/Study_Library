---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/03_Statistics_options_AUTO_UPDATE_STA"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Statistics options - AUTO_UPDATE_STATISTICS option

[← Statistics options - AUTO_CREATE_STATISTICS option](<02_Statistics_options_AUTO_CREATE_STA.md>) · [Statistics options - AUTO_UPDATE_STATISTICS_ASYNC →](<04_Statistics_options_AUTO_UPDATE_STA.md>) · section 3/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you turn on the automatic update statistics option, [AUTO_UPDATE_STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#auto_update_statistics), the Query Optimizer determines when statistics might be out-of-date and updates them when a query uses them. This action is also known as statistics recompilation. Statistics become out-of-date after modifications from insert, update, delete, or merge operations change the data distribution in the table or indexed view. The Query Optimizer counts the number of row modifications since the last statistics update and compares that number to a threshold to determine if statistics might be out-of-date. The threshold is based on the table cardinality, which is the number of rows in the table or indexed view.

Marking statistics as out-of-date based on row modifications happens even when the `AUTO_UPDATE_STATISTICS` option is `OFF`. When the `AUTO_UPDATE_STATISTICS` option is `OFF`, the system doesn't update statistics, even when it marks them as out-of-date. Plans continue to use the out-of-date statistics objects. Setting `AUTO_UPDATE_STATISTICS` to `OFF` can cause suboptimal query plans and degraded query performance. Set the `AUTO_UPDATE STATISTICS` option to `ON`.

- Up to SQL Server 2014 (12.x), the Database Engine uses a recompilation threshold based on the number of rows in the table or indexed view at the time statistics were evaluated. The threshold is different depending on whether a table is temporary or permanent.

  | Table type | Table cardinality (*n*) | Recompilation threshold (# modifications) |
  | --- | --- | --- |
  | Temporary | *n* < 6 | 6 |
  | Temporary | 6 <= *n* <= 500 | 500 |
  | Permanent | *n* <= 500 | 500 |
  | Temporary or permanent | *n* > 500 | 500 + (0.20 * *n*) |

  For example, if your table contains 20,000 rows, the calculation is `500 + (0.2 * 20,000) = 4,500` and the statistics are updated every 4,500 modifications.

- Starting with SQL Server 2016 (13.x) and with the [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) 130, the Database Engine uses a decreasing, dynamic statistics recompilation threshold that adjusts according to the table cardinality at the time statistics were evaluated. With this change, statistics on large tables are updated more frequently. However, if a database has a compatibility level below 130, the SQL Server 2014 (12.x) thresholds apply.

  | Table type | Table cardinality (*n*) | Recompilation threshold (# modifications) |
  | --- | --- | --- |
  | Temporary | `n < 6` | 6 |
  | Temporary | `6 <= n <= 500` | 500 |
  | Permanent | `n <= 500` | 500 |
  | Temporary or permanent | `n > 500` | `MIN ( 500 + (0.20 * n), SQRT(1,000 * n) )` |

  For example, if your table contains 2 million rows, the calculation is the minimum of `500 + (0.20 * 2,000,000) = 400,500` and `SQRT(1,000 * 2,000,000) = 44,721`. This means the statistics are updated every 44,721 modifications.

> **Important**
> In SQL Server 2008 R2 (10.50.x) through SQL Server 2014 (12.x), or in SQL Server 2016 (13.x) and later versions with [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) 120 and lower versions, enable [trace flag 2371](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql) so that SQL Server uses a decreasing, dynamic statistics update threshold.

While recommended for all scenarios, enabling trace flag 2371 is optional. However, you can use the following guidance for enabling the trace flag 2371 in your pre-SQL Server 2016 (13.x) environment:

- If you're on an SAP system, enable this trace. For more information, see this [blog on trace flag 2371](https://learn.microsoft.com/en-us/archive/blogs/saponsqlserver/changes-to-automatic-update-statistics-in-sql-server-traceflag-2371).
- If you have to rely on a nightly job to update statistics because the current automatic update isn't triggered frequently enough, consider enabling trace flag 2371 to adjust the threshold to table cardinality.

The Query Optimizer checks for out-of-date statistics before compiling a query and before executing a cached query plan. Before it compiles a query, the Query Optimizer uses the columns, tables, and indexed views in the query predicate to determine which statistics might be out-of-date. Before it executes a cached query plan, the Database Engine verifies that the query plan references up-to-date statistics.

The `AUTO_UPDATE_STATISTICS` option applies to statistics objects created for indexes, single-columns in query predicates, and statistics created with the [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql) statement. This option also applies to filtered statistics.

You can use the [sys.dm_db_stats_properties](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-stats-properties-transact-sql) to accurately track the number of rows changed in a table and decide if you want to update statistics manually.

`AUTO_UPDATE_STATISTICS` is always `OFF` for memory-optimized tables.
