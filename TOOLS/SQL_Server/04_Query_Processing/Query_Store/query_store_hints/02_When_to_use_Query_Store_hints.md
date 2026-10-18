---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints/02_When_to_use_Query_Store_hints"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints - When to use Query Store hints

[← Overview](<01_Overview.md>) · [Query Store hints system stored procedures →](<03_Query_Store_hints_system_stored_pr.md>) · section 2/7 of [Query Store hints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about the Query Store hints feature, which can be used to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As the name suggests, this feature extends and depends on the [Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>). Query Store enables the capturing of queries, execution plans, and associated runtime statistics. Query Store greatly simplifies the overall performance tuning customer experience. SQL Server 2016 (13.x) first introduced Query Store, and now it's enabled by default in SQL Server 2022 (16.x), Azure SQL Managed Instance, Azure SQL Database, and SQL database in Microsoft Fabric.

![The workflow for Query Store Hints.](<../../../_media/query_store_hints_f78329.png>)
      First the query is executed, then captured by Query Store. Then the DBA creates a Query Store hint on a query. Thereafter, the query is executed using the Query Store hint.

Examples where Query Store hints can help with query-level performance issues:

- Recompile a query on each execution.
- Cap the memory grant size for a bulk insert operation.
- Limit the maximum degree of parallelism when updating statistics.
- Use a Hash join instead of a Nested Loops join.
- Use [compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) 110 for a specific query while keeping everything else in the database at compatibility level 150.
- Disable row goal optimization for a `SELECT TOP` query.

To use Query Store hints:

1. Identify the Query Store `query_id` of the query statement you wish to modify. You can do this in various ways:
   - Querying the [Query Store catalog views (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/query-store-catalog-views-transact-sql).
   - Using SQL Server Management Studio built-in Query Store reports.
   - Using Azure portal Query Performance Insight for Azure SQL Database.

1. Execute `sys.sp_query_store_set_hints` with the `query_id` and query hint string you wish to apply to the query. This string can contain one or more query hints. For complete information, see [sys.sp_query_store_set_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql).

Once created, Query Store hints are persisted and survive restarts and failovers. Query Store hints override hard-coded statement-level hints and existing plan guide hints.

If a query hint contradicts what is possible for query optimization, query execution isn't blocked and the hint isn't applied. In the cases where a hint would cause a query to fail, the hint is ignored, and the latest failure details can be viewed in [sys.query_store_query_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-hints-transact-sql).

### Before you use Query Store hints

Consider the following before you start using Query Store hints.

- Complete [statistics maintenance](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>) and [index maintenance](<../../../02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>) (if necessary) before evaluating queries for potential new Query Store hints. Statistics maintenance, and to a lesser degree index maintenance might resolve the problem that requires a query hint otherwise.
- Before using Query Store hints, test your application database on the latest [compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level) to see if that solves the problem that requires a query hint.
  - For example, Parameter Sensitive Plan (PSP) optimization was introduced in SQL Server 2022 (16.x) under compatibility level 160. It uses multiple active plans per query to address nonuniform data distributions. If your environment can't use the latest compatibility level, Query Store hints using the `RECOMPILE` hint can be used on any supporting compatibility level.
- Query Store hints override the Database Engine default query plan behavior. You should only use Query Store hints when it's necessary to address performance related issues.
- You should reevaluate Query Store hints, statement level hints, plan guides, and Query Store forced plans any time data volume and distribution changes and during database migrations projects. Changes in data volume and distribution might cause Query Store hints to generate suboptimal execution plans.
