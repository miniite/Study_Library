---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints_best_practices/01_Use_cases_for_Query_Store_hints"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints best practices - Use cases for Query Store hints

[← overview](<_index.md>) · [Query Store hints considerations →](<02_Query_Store_hints_considerations.md>) · section 1/2 of [Query Store hints best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Best practices for the Query Store hints feature, which helps you to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following use cases as ideal of Query Store hints. For more information, see [When to use Query Store hints](<../query_store_hints/02_When_to_use_Query_Store_hints.md#when-to-use-query-store-hints>).

> **Caution**
> Because the SQL Server Query Optimizer typically selects the best execution plan for a query, we recommend only using hints as a last resort for experienced developers and database administrators. For more information, see [Query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).

### When code cannot be changed

Using Query Store hints allows you to influence the execution plans of queries without changing application code or database objects. No other feature allows for you to apply query hints quickly and easily.

You can use Query Store hints, for example to benefit extract-transform-load (ETL) workloads, without redeploying code. Learn how to improve bulk loading with Query Store hints with this 14-minute video:

> [!VIDEO https://channel9.msdn.com/Shows/data-exposed/using-query-store-hints-to-optimize-memory-grants-improving-performance/player?WT.mc_id=dataexposed-c9-niner]

Query Store hints are lightweight query tuning methods, but if a query becomes problematic it should be addressed with more substantial code changes. If you're regularly finding the need to apply Query Store hints to a query, consider a larger query rewrite. The SQL Server Query Optimizer typically selects the best execution plan for a query. We recommend only using hints as a last resort for experienced developers and database administrators.

For information on which query hints can be applied, see [Supported query hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql#supported-query-hints).

### Under high transaction load or with mission critical code

If code changes are impractical because of high uptime requirements or transactional load, Query Store hints can apply query hints to existing query workloads quickly. Adding and removing Query Store hints is easy.

Query Store hints can be added and removed to batches of queries to adjust performance for windows timed for bursts of exceptional workload.

### As a replacement for plan guides

Previous to Query Store hints, a developer would have to rely on [plan guides](<../../Plan_Guides/plan_guides/_index.md>) to accomplish similar tasks, which can be complex to use. Query Store hints are integrated with Query Store features of SQL Server Management Studio (SSMS), for visual exploration of queries.

With plan guides, searching through all plans using query snippets is necessary. The Query Store hints feature doesn't require exact matching queries to affect the resulting query plan. Query Store hints can be applied to a `query_id` in the Query Store dataset.

Query Store hints override hard-coded statement-level hints and existing plan guides.

### Consider a newer compatibility level

Query Store hints can be a valuable method when a newer database compatibility level isn't available to you due to vendor specification or larger testing delays, for example. When a higher compatibility level is available to a database, consider upgrading the database compatibility level of an individual query to take advantage of the latest performance optimizations and features of SQL Server.

For example, if you have a SQL Server 2022 (16.x) instance with a database in compatibility level 140, you can still use Query Store hints to run individual queries in compatibility level 160. You could use the following hint:

```sql
EXECUTE sys.sp_query_store_set_hints
    @query_id = 39,
    @query_hints = N'OPTION(USE HINT(''QUERY_OPTIMIZER_COMPATIBILITY_LEVEL_160''))';
```

For a complete tutorial, see [Query Store hints Examples](<../query_store_hints/06_Examples.md#examples>).

### Consider an older compatibility level after upgrade

Another case where Query Store hints can help is where queries can't be modified directly after a SQL Server instance migration or upgrade. Use Query Store hints to apply a prior compatibility level for a query until it can be rewritten or otherwise addressed to perform well in the latest compatibility level. Identify outlier queries that regressed with a higher compatibility level using the [Query Store's regressed queries report](<../monitoring_performance_by_using_the_query_sto/_index.md>), using the [Query Tuning Assistant](<../../Tuning_Methodology/upgrade_dbcompat_using_qta/_index.md>) tool during a migration, or other query-level application telemetry. For more information on the differences between compatibility levels, review the [Differences between compatibility levels](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level#differences-between-compatibility-levels).

After performance testing the new compatibility level and deploying Query Store hints in this way, you can upgrade the entire database's compatibility level while keeping key problematic queries on the prior compatibility level, without any code changes.

### Block future execution of problematic queries

You can use the `ABORT_QUERY_EXECUTION` query hint to block future execution of known problematic queries, for example nonessential queries causing high resource consumption and affecting critical application workloads.

> **Note**
> The [ABORT_QUERY_EXECUTION](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint_abort_query_execution) query hint is available only in Azure SQL Database, Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup>, and SQL Server 2025 (17.x).

For example, to block future execution of `query_id` 39, execute [sys.sp_query_store_set_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql) as follows:

```sql
EXECUTE sys.sp_query_store_set_hints
    @query_id = 39,
    @query_hints = N'OPTION (USE HINT (''ABORT_QUERY_EXECUTION''))';
```

To unblock the same query, execute [sys.sp_query_store_clear_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-clear-hints-transact-sql):

```sql
EXECUTE sys.sp_query_store_clear_hints @query_id = 39;
```

For more information, see Query Store hint [examples](<../query_store_hints/06_Examples.md#examples>).

The following considerations apply:

- When you specify this hint for a query, an attempt to execute the query fails with error 8778, severity 16, *Query execution has been aborted because the ABORT_QUERY_EXECUTION hint was specified.*
- To unblock a query, you can clear the hint by passing the `query_id` value to the `@query_id` parameter in the [sys.sp_query_store_clear_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-clear-hints-transact-sql) stored procedure.
  - This stored procedure clears all hints for a query. If you want to retain existing hints while unblocking the query, use [sys.sp_query_store_set_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql), removing the `ABORT_QUERY_EXECUTION` hint but keeping other hints.
- You can use system views to find queries in Query Store that are blocked, as in the following example query:

  ```sql
  SELECT qsh.query_id,
         q.query_hash,
         qt.query_sql_text
  FROM sys.query_store_query_hints AS qsh
       INNER JOIN sys.query_store_query AS q
           ON qsh.query_id = q.query_id
       INNER JOIN sys.query_store_query_text AS qt
           ON q.query_text_id = qt.query_text_id
  WHERE UPPER(qsh.query_hint_text) LIKE '%ABORT[_]QUERY[_]EXECUTION%';
  ```

- To get the `query_id` value, at least one query execution must be recorded in Query Store. This execution doesn't have to be successful. This means that future execution of timed out or canceled queries can be blocked.

- If you need to block or unblock all queries with a specific query hash, consider using an automation script. For example, [dbo.sp_query_store_modify_hints_by_query_hash](https://github.com/microsoft/sql-server-samples/blob/master/samples/features/query-store/sp_query_store_modify_hints_by_query_hash.sql) is a sample stored procedure that calls the `sys.sp_query_store_set_hints` or `sys.sp_query_store_clear_hints` system stored procedure in a loop for all `query_id` values matching a query hash.
- If a query is already executing when you block it, its execution continues. You can use the [KILL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/kill-transact-sql) statement to abort the query.
  - Execution of killed queries isn't recorded in Query Store. If the query isn't yet in Query Store, you need to let the query complete or time out to get a `query_id` that you can block.
- When a query is blocked by the `ABORT_QUERY_EXECUTION` hint, the `execution_type` and `execution_type_desc` columns in the [sys.query_store_runtime_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-runtime-stats-transact-sql) view are set to 4 and **Exception** respectively.
- As with all Query Store hints, you need to have the `ALTER` permission on the database to set and clear the `ABORT_QUERY_EXECUTION` hint.
