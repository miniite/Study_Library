---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/09_Determine_which_statistics_the_Que"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Determine which statistics the Query Optimizer used

[← When to update statistics](<08_When_to_update_statistics.md>) · [Queries that use statistics effectively →](<10_Queries_that_use_statistics_effect.md>) · section 9/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can find the statistics objects the Query Optimizer uses when it compiles a query by inspecting an estimated or actual [execution plan](<../../../04_Query_Processing/Execution_Plans/execution_plans.md>). When you inspect an execution plan, the `OptimizerStatsUage` element contains `StatisticsInfo` elements which contain information on the statistics objects the Query Optimizer loaded during compilation. The `StatisticsInfo` elements contain the statistics object name, the database, schema, and table it belongs to, the modification count at compile time, the sampling percent, and when it was last updated.

Use any of the following techniques to inspect the execution plan:

- In SQL Server Management Studio, select **Include Actual Execution Plan** (Ctrl+M) before running the query. In the **Execution plan** tab that appears with the results, you can: 
    - Right-click inside the graphical plan and select **Show Execution Plan XML**. Look for the `OptimizerStatsUsage` element and each child `StatisticsInfo` element.
    - Select the final (left-most) operator. (In the case of a `SELECT` query, this operator is a `SELECT` node.) In the **Properties** window, expand the **OptimizerStatsUsage** node, and view information about the statistics objects used in the query.
- Run [SET STATISTICS XML ON](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-xml-transact-sql) before the query. Select the hyperlink that appears with the results to view the execution plan XML.
- Query [sys.dm_exec_query_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-plan-transact-sql) or [sys.dm_exec_query_statistics_xml](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-statistics-xml-transact-sql) for recent queries.
- Read a previously captured plan from [Query Store](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>) using [sys.query_store_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-transact-sql).

Each `StatisticsInfo` element looks like the following XML fragment from a query on the `AdventureWorks2022` sample database:

```xml
<StatisticsInfo 
    Database="[AdventureWorks2022]" 
    Schema="[Sales]" 
    Table="[SalesOrderDetail]" 
    Statistics="[IX_SalesOrderDetail_ProductID]" 
    ModificationCount="0" 
    SamplingPercent="100" 
    LastUpdate="2025-09-07T15:32:16.89" />
```

| Attribute | Meaning |
| --- | --- |
| `Database`, `Schema`, `Table` | The object the statistic belongs to. |
| `Statistics` | Name of the statistics object in the database. Use this name with [DBCC SHOW_STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-show-statistics-transact-sql) or [sys.stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-stats-transact-sql) to inspect the histogram and density vector. |
| `ModificationCount` | Number of data modifications since the statistic was last updated, at the time the plan compiled. A large value relative to table size indicates that the statistic was stale during compilation. |
| `SamplingPercent` | Percentage of rows sampled to build the statistic. Lower values can produce less accurate histograms for skewed data. |
| `LastUpdate` | Timestamp of the last statistics update. If the [AUTO_UPDATE_STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#auto_update_statistics--on--off--1) option is enabled on the database, the database automatically updates statistics when needed.|

> **Note**
> `StatisticsInfo` reflects statistics that were available and considered during plan compilation. If a `StatisticsInfo` entry is missing for a column your query filters on, the query optimizer didn't identify relevant statistics, which is a potential source of poor performance.

To check current freshness and modification counts for a statistic object, use [sys.dm_db_stats_properties](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-stats-properties-transact-sql). For example, the following query provides the current metrics for a statistic object named `IX_SalesOrderDetail_ProductID` on the table `Sales.SalesOrderDetail`:

```sql
SELECT
    OBJECT_SCHEMA_NAME(s.object_id) AS schema_name,
    OBJECT_NAME(s.object_id)        AS table_name,
    s.name                          AS statistics_name,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.modification_counter
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) AS sp
WHERE s.object_id = OBJECT_ID(N'Sales.SalesOrderDetail')
  AND s.name = N'IX_SalesOrderDetail_ProductID';
```

To determine whether the current database's [automatic statistics creation and update options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#auto_update_statistics) are enabled, use:

```sql
SELECT [name],
    is_auto_create_stats_on,
    is_auto_update_stats_on,
    is_auto_update_stats_async_on
FROM sys.databases
WHERE [name] = DB_NAME();
```

<a id="DesignStatistics"></a>
