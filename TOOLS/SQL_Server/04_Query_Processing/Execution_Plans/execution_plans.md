---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/execution_plans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Execution plan overview

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about execution plans or query plans, which the Query Optimizer creates for the SQL Server Database Engine to run queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

To be able to execute queries, the SQL Server Database Engine must analyze the statement to determine an efficient way to access the required data and process it. This analysis is handled by a component called the Query Optimizer. The input to the Query Optimizer consists of the query, the database schema (table and index definitions), and the database statistics. The Query Optimizer builds one or more *query execution plans*, sometimes referred to as *query plans* or *execution plans*. The Query Optimizer chooses a query plan using a set of heuristics to balance compilation time and plan optimality in order to find a good query plan.

> **Tip**
> For more information on query processing and query execution plans, see the sections [Optimizing SELECT statements](<../Query_Optimizer/query_processing_architecture_guide/_index.md>) and [Execution plan caching and reuse](<../Query_Optimizer/query_processing_architecture_guide/14_Execution_plan_caching_and_reuse.md#execution-plan-caching-and-reuse>) of the Query processing architecture guide.
>
> For information on viewing execution plans in SQL Server Management Studio, see [Display and save execution plans](<display_and_save_execution_plans.md>).

A query execution plan is the definition of:

- **The sequence in which the source tables are accessed.**

  Typically, there are many sequences in which the database server can access the base tables to build the result set. For example, if a `SELECT` statement references three tables, the database server could first access `TableA`, use the data from `TableA` to extract matching rows from `TableB`, and then use the data from `TableB` to extract data from `TableC`. The other sequences in which the database server could access the tables are:  
  `TableC`, `TableB`, `TableA`, or  
  `TableB`, `TableA`, `TableC`, or  
  `TableB`, `TableC`, `TableA`, or  
  `TableC`, `TableA`, `TableB`

- **The methods used to extract data from each table.**

  Generally, there are different methods for accessing the data in each table. If only a few rows with specific key values are required, the database server can use an index. If all the rows in the table are required, the database server can ignore the indexes and perform a table scan. If all the rows in a table are required but there's an index whose key columns are in an `ORDER BY`, performing an index scan instead of a table scan might save a separate result set. If a table is small, table scans might be the most efficient method for almost all access to the table.

- **The methods used to compute calculations, and how to filter, aggregate, and sort data from each table.**

  As data is accessed from tables, there are different methods to perform calculations over data such as computing scalar values, and to aggregate and sort data as defined in the query text, for example when using a `GROUP BY` or `ORDER BY` clause, and how to filter data, for example when using a `WHERE` or `HAVING` clause.

## Related content

- [Monitor and Tune for Performance](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/monitor_and_tune_for_performance.md>)
- [Performance monitoring and tuning tools](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/performance_monitoring_and_tuning_tools/_index.md>)
- [Query processing architecture guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>)
- [Live query statistics](<live_query_statistics.md>)
- [Activity Monitor](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/activity_monitor.md>)
- [Monitor performance by using the Query Store](<../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>)
- [sys.dm_exec_query_statistics_xml (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-statistics-xml-transact-sql)
- [sys.dm_exec_query_profiles (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-profiles-transact-sql)
- [Set trace flags with DBCC TRACEON (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql)
- [Logical and physical showplan operator reference](<showplan_logical_and_physical_operators_refer/_index.md>)
- [Query Profiling Infrastructure](<query_profiling_infrastructure/_index.md>)
- [Display and save execution plans](<display_and_save_execution_plans.md>)
- [Compare and Analyze Execution Plans](<compare_and_analyze_execution_plans.md>)
- [Plan Guides](<../Plan_Guides/plan_guides/_index.md>)
