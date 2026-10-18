---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/04_Statistics_options_AUTO_UPDATE_STA"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Statistics options - AUTO_UPDATE_STATISTICS_ASYNC

[← Statistics options - AUTO_UPDATE_STATISTICS option](<03_Statistics_options_AUTO_UPDATE_STA.md>) · [Statistics options - AUTO_DROP option →](<05_Statistics_options_AUTO_DROP_optio.md>) · section 4/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The asynchronous statistics update option, [AUTO_UPDATE_STATISTICS_ASYNC](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#auto_update_statistics_async), determines whether the Query Optimizer uses synchronous or asynchronous statistics updates. By default, the asynchronous statistics update option is `OFF`, and the Query Optimizer updates statistics synchronously. The `AUTO_UPDATE_STATISTICS_ASYNC` option applies to statistics objects created for indexes, single columns in query predicates, and statistics created with the [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql) statement.

> **Note**
> To set the asynchronous statistics update option in SQL Server Management Studio, in the *Options* page of the *Database Properties* window, set both *Auto Update Statistics* and *Auto Update Statistics Asynchronously* to **True**.

Statistics updates can be either synchronous (the default) or asynchronous.

- With synchronous statistics updates, queries always compile and execute with up-to-date statistics. When statistics are out-of-date, the Query Optimizer waits for updated statistics before compiling and executing the query.

- With asynchronous statistics updates, queries compile with existing statistics even if the existing statistics are out-of-date. The Query Optimizer could choose a suboptimal query plan if statistics are out-of-date when the query compiles. Statistics are typically updated soon thereafter. Queries that compile after the stats updates complete benefit from using the updated statistics.

Consider using synchronous statistics when you perform operations that change the distribution of data, such as truncating a table or performing a bulk update of a large percentage of the rows. If you don't manually update the statistics after completing the operation, using synchronous statistics ensures statistics are up-to-date before queries need them.

Consider using asynchronous statistics to achieve more predictable query response times for the following scenarios:

- Your application frequently executes the same query, similar queries, or similar cached query plans. Your query response times might be more predictable with asynchronous statistics updates than with synchronous statistics updates because the Query Optimizer can execute incoming queries without waiting for up-to-date statistics. This avoids delaying some queries and not others.

- Your application has experienced client request timeouts caused by one or more queries waiting for updated statistics. In some cases, waiting for synchronous statistics could cause applications with aggressive timeouts to fail.

> **Note**
> Statistics on local temporary tables are always updated synchronously regardless of the `AUTO_UPDATE_STATISTICS_ASYNC` option. Statistics on global temporary tables are updated synchronously or asynchronously according to the `AUTO_UPDATE_STATISTICS_ASYNC` option set for the user database.

Asynchronous statistics update is performed by a background request. When the request is ready to write updated statistics to the database, it attempts to acquire a schema modification lock on the statistics metadata object. If a different session is already holding a lock on the same object, asynchronous statistics update is blocked until the schema modification lock can be acquired. Similarly, sessions that need to acquire a schema stability (Sch-S) lock on the statistics metadata object to compile a query can be blocked by the asynchronous statistics update background session, which is already holding or waiting to acquire the schema modification lock. Therefore, for workloads with very frequent query compilations and frequent statistics updates, using asynchronous statistics can increase the likelihood of concurrency issues due to lock blocking.

In Azure SQL Database, Azure SQL Managed Instance, and beginning in SQL Server 2022 (16.x), you can avoid potential concurrency issues using asynchronous statistics update if you enable the `ASYNC_STATS_UPDATE_WAIT_AT_LOW_PRIORITY` [database-scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql). With this configuration enabled, the background request waits to acquire the schema modification (Sch-M) lock and persist the updated statistics on a separate low-priority queue, allowing other requests to continue compiling queries with existing statistics. Once no other session is holding a lock on the statistics metadata object, the background request acquires its schema modification lock and update statistics. In the unlikely event that the background request can't acquire the lock within a timeout period of several minutes, the asynchronous statistics update is aborted, and the statistics aren't updated until another automatic statistics update is triggered, or until statistics are [updated manually](<../../Statistics_Maintenance/update_statistics.md>).

> **Note**
> The `ASYNC_STATS_UPDATE_WAIT_AT_LOW_PRIORITY` database scoped configuration option is available in Azure SQL Database, Azure SQL Managed Instance, and in SQL Server beginning with SQL Server 2022 (16.x).
