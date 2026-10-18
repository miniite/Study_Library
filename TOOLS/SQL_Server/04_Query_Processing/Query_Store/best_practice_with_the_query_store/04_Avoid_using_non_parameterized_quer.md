---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/best_practice_with_the_query_store/04_Avoid_using_non_parameterized_quer"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for monitoring workloads with Query Store - Avoid using non-parameterized queries

[← Verify that Query Store collects query data continuously](<03_Verify_that_Query_Store_collects_q.md>) · [Check the status of forced plans regularly →](<05_Check_the_status_of_forced_plans_r.md>) · section 4/8 of [Best practices for monitoring workloads with Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn best practices for using SQL Server Query Store with your workload, such as using the latest SQL Server Management Studio and Query Performance Insight.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using non-parameterized queries when that isn't necessary isn't a best practice. An example is in the case of ad hoc analysis. Cached plans can't be reused, which forces Query Optimizer to compile queries for every unique query text. For more information, see [Guidelines for using forced parameterization](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

Also, Query Store can rapidly exceed the size quota because of a potentially large number of different query texts and consequently a large number of different execution plans with similar shape. As a result, performance of your workload is suboptimal, and Query Store might switch to read-only mode or constantly delete data to try to keep up with the incoming queries.

Consider the following options:

- Parameterize queries where applicable. For example, wrap queries inside a stored procedure or `sp_executesql`. For more information, see [Parameters and execution plan reuse](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).
- Use the [optimize for ad hoc workloads](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/optimize-for-ad-hoc-workloads-server-configuration-option) option if your workload contains many single-use ad hoc batches with different query plans.
  - Compare the number of distinct query_hash values with the total number of entries in `sys.query_store_query`. If the ratio is close to 1, your ad hoc workload generates different queries.
- Apply [forced parameterization](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) for the database or for a subset of queries if the number of different query plans isn't large.
  - Use a [plan guide](<../../Plan_Guides/specify_query_parameterization_behavior_by_us.md>) to force parameterization only for the selected query.
  - Configure forced parameterization by using the [parameterization database option](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-properties-options-page#miscellaneous) command, if there are a small number of different query plans in your workload. An example is when the ratio between the count of distinct query_hash and the total number of entries in `sys.query_store_query` is much less than 1.
- Set `QUERY_CAPTURE_MODE` to `AUTO` to automatically filter out ad hoc queries with small resource consumption.

> **Tip**
> When using an Object-Relational Mapping (ORM) solution such as Entity Framework (EF), application queries like manual LINQ query trees or certain raw SQL queries might not be parameterized, which affects plan re-use and the ability to track queries in the Query Store. For more information, see [EF Query caching and parameterization](https://learn.microsoft.com/en-us/ef/core/performance/advanced-performance-topics) and [EF Raw SQL Queries](https://learn.microsoft.com/en-us/ef/core/querying/raw-sql).

### Find non-parameterized queries in Query Store

You can find the number of plans stored in Query Store using the below query, using Query Store DMVs, in SQL Server, Azure SQL Managed Instance, or Azure SQL Database:

```sql
SELECT count(Pl.plan_id) AS plan_count,
       Qry.query_hash,
       Txt.query_text_id,
       Txt.query_sql_text
FROM sys.query_store_plan AS Pl
     INNER JOIN sys.query_store_query AS Qry
         ON Pl.query_id = Qry.query_id
     INNER JOIN sys.query_store_query_text AS Txt
         ON Qry.query_text_id = Txt.query_text_id
GROUP BY Qry.query_hash, Txt.query_text_id, Txt.query_sql_text
ORDER BY plan_count DESC;
```

The following sample creates an [Extended Events overview](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/_index.md>) to capture the event `query_store_db_diagnostics`, which can be useful in diagnosing query resource consumption. In SQL Server, this extended event session creates an event file in the SQL Server Log folder by default. For example, in a default SQL Server 2019 (15.x) installation on Windows, the event file (.xel file) should be created in the folder `C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Log`. For Azure SQL Managed Instance, specify an Azure Blob Storage location instead. For more information, see [XEvent event_file for Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-code-event-file#phase-2-transact-sql-code-that-uses-azure-storage-container). The event 'qds.query_store_db_diagnostics' isn't available for Azure SQL Database.

```sql
CREATE EVENT SESSION [QueryStore_Troubleshoot] ON SERVER
ADD EVENT qds.query_store_db_diagnostics
(
    ACTION (sqlos.system_thread_id,
        sqlos.task_address,
        sqlos.task_time,
        sqlserver.database_id,
        sqlserver.database_name)
)
ADD TARGET package0.event_file
(
    SET filename = N'QueryStore',
    max_file_size = (100)
)
WITH
(
    MAX_MEMORY = 4096 KB,
    EVENT_RETENTION_MODE = ALLOW_SINGLE_EVENT_LOSS,
    MAX_DISPATCH_LATENCY = 30 SECONDS,
    MAX_EVENT_SIZE = 0 KB,
    MEMORY_PARTITION_MODE = NONE,
    TRACK_CAUSALITY = OFF,
    STARTUP_STATE = OFF
);
```

With this data you can find plan count in the Query Store, and also many other stats as well. Look for the `plan_count`, `query_count`, `max_stmt_hash_map_size_kb`, and `max_size_mb` columns in the event data, in order to understand the amount of memory used and number of plans that are tracked by Query Store. If the plan count is higher than normal, it might indicate an increase in non-parameterized queries. Use the below Query Store DMVs query to review the parameterized queries and non-parameterized queries in the Query Store.

For parameterized queries:

```sql
SELECT qsq.query_id,
       qsqt.query_sql_text
FROM sys.query_store_query AS qsq
     INNER JOIN sys.query_store_query_text AS qsqt
         ON qsq.query_text_id = qsqt.query_text_id
WHERE qsq.query_parameterization_type <> 0
      OR qsqt.query_sql_text LIKE '%@%';
```

For non-parameterized queries:

```sql
SELECT qsq.query_id,
       qsqt.query_sql_text
FROM sys.query_store_query AS qsq
     INNER JOIN sys.query_store_query_text AS qsqt
         ON qsq.query_text_id = qsqt.query_text_id
WHERE query_parameterization_type = 0;
```

<a id="Drop"></a>

## Avoid a DROP and CREATE pattern for containing objects

Query Store associates query entry with a containing object, such as stored procedure, function, and trigger. When you re-create a containing object, a new query entry is generated for the same query text. This prevents you from tracking performance statistics for that query over time and using a plan forcing mechanism. To avoid this situation, use the `ALTER <object>` process to change a containing object definition whenever it's possible.

<a id="CheckForced"></a>
