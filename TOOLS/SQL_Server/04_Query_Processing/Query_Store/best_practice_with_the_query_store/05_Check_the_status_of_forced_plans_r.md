---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/best_practice_with_the_query_store/05_Check_the_status_of_forced_plans_r"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for monitoring workloads with Query Store - Check the status of forced plans regularly

[← Avoid using non-parameterized queries](<04_Avoid_using_non_parameterized_quer.md>) · [Use Query Store in mission-critical servers →](<06_Use_Query_Store_in_mission_critica.md>) · section 5/8 of [Best practices for monitoring workloads with Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn best practices for using SQL Server Query Store with your workload, such as using the latest SQL Server Management Studio and Query Performance Insight.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Plan forcing is a convenient mechanism to fix performance for the critical queries and make them more predictable. As with plan hints and plan guides, forcing a plan isn't a guarantee that it will be used in future executions. Typically, when database schema changes in a way that objects referenced by the execution plan are altered or dropped, plan forcing starts failing. In that case, SQL Server falls back to query recompilation while the actual forcing failure reason is surfaced in [sys.query_store_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-transact-sql). The following query returns information about forced plans:

```sql
USE [QueryStoreDB];
GO

SELECT p.plan_id, p.query_id, q.object_id as containing_object_id,
    force_failure_count, last_force_failure_reason_desc
FROM sys.query_store_plan AS p
JOIN sys.query_store_query AS q on p.query_id = q.query_id
WHERE is_forced_plan = 1;
```

For a full list of reasons, see [sys.query_store_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-transact-sql). You can also use the **query_store_plan_forcing_failed** XEvent to track and troubleshoot plan forcing failures.

> **Tip**
> In Azure SQL Database, consider the [Query Store hints](<../query_store_hints/_index.md>) feature for forcing query hints on queries without code changes. For more information and examples, see [Query Store hints](<../query_store_hints/_index.md>).

<a id="Renaming"></a>

## Avoid renaming databases for queries with forced plans

Execution plans reference objects by using three-part names like `database.schema.object`.

If you rename a database, plan forcing fails, which causes recompilation in all subsequent query executions.

<a id="Recovery"></a>
