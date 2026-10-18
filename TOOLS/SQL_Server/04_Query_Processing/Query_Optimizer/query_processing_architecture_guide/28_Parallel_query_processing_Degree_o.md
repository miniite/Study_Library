---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/28_Parallel_query_processing_Degree_o"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Parallel query processing - Degree of parallelism (DOP)

[← Parallel query processing](<27_Parallel_query_processing.md>) · [Parallel query processing - Parallel query example →](<29_Parallel_query_processing_Parallel.md>) · section 28/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a id="DOP"></a>

The Database Engine automatically detects the best degree of parallelism for each instance of a parallel query execution or index data definition language (DDL) operation. It determines this value based on the following criteria:

1. Whether SQL Server is **running on a computer that has more than one microprocessor or CPU**, such as a symmetric multiprocessing computer (SMP). Only computers that have more than one CPU can use parallel queries.

1. Whether **sufficient worker threads are available**. Each query or index operation requires a certain number of worker threads to execute. Executing a parallel plan requires more worker threads than a serial plan, and the number of required worker threads increases with the degree of parallelism. When the worker thread requirement of the parallel plan for a specific degree of parallelism can't be satisfied, the SQL Server Database Engine automatically decreases the degree of parallelism, or runs the parallel plan serially.

1. The **type of query or index operation executed**. Index operations that create or rebuild an index, or drop a clustered index and queries that use CPU cycles heavily are the best candidates for a parallel plan. For example, joins of large tables, large aggregations, and sorting of large result sets are good candidates. Basic queries, frequently found in transaction processing applications, find the extra coordination required to execute a query in parallel outweigh the potential performance boost. To distinguish between queries that benefit from parallelism and those that don't benefit, the SQL Server Database Engine compares the estimated cost of executing the query or index operation with the [cost threshold for parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-cost-threshold-for-parallelism-server-configuration-option) value. Users can change the default value of `5` by using [sp_configure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql) if proper testing finds that a different value is better suited for the running workload.

1. Whether there are a **sufficient number of rows to process**. If the Query Optimizer determines that the number of rows is too low, it doesn't introduce exchange operators to distribute the rows. Thus, the operators are executed serially. Executing the operators in a serial plan avoids scenarios when the startup, distribution, and coordination costs exceed the gains achieved by parallel operator execution.

1. Whether **current statistics are available**. If the highest degree of parallelism isn't possible, lower degrees are considered before the parallel plan is abandoned. For example, when you create a clustered index on a view, statistics can't be evaluated, because the clustered index doesn't yet exist. In this case, the SQL Server Database Engine can't provide the highest degree of parallelism for the index operation. However, some operators, such as sorting and scanning, can still benefit from parallel execution.

> **Note**
> Parallel index operations are only available in SQL Server Enterprise, Developer, and Evaluation editions.

At execution time, the SQL Server Database Engine determines whether the current system workload and configuration information previously described allow for parallel execution. If parallel execution is warranted, the SQL Server Database Engine determines the optimal number of worker threads and spreads the execution of the parallel plan across those worker threads. When a query or index operation starts executing on multiple worker threads for parallel execution, the same number of worker threads is used until the operation is completed. The SQL Server Database Engine re-examines the optimal number of worker thread decisions every time an execution plan is retrieved from the plan cache. For example, one execution of a cached parallel plan can run serially, a later execution of the same plan can use three worker threads, and a third execution can use four worker threads.

The update and delete operators in a parallel query execution plan are executed serially, but the `WHERE` clause of an `UPDATE` or a `DELETE` statement might be executed in parallel. The actual data changes are then serially applied to the database.

Starting with database compatibility level 110, the `SELECT ... INTO` statement can be executed in parallel. Other forms of insert operators work the same way as described in previous versions.

Starting with database compatibility level 130, the `INSERT ... SELECT` statement can be executed in parallel when inserting into heaps or clustered columnstore indexes (CCI), and using the `TABLOCK` hint. Inserts into local temporary tables (identified by the `#` prefix) and global temporary tables (identified by `##` prefixes) are also enabled for parallelism using the `TABLOCK` hint. For more information, see [INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql#best-practices).

Static and keyset-driven cursors can be populated by parallel execution plans. However, the behavior of dynamic cursors can be provided only by serial execution. The Query Optimizer always generates a serial execution plan for a query that is part of a dynamic cursor.

<a id="overriding-degrees-of-parallelism"></a>

#### Override degrees of parallelism

The degree of parallelism sets the number of processors to use in parallel plan execution. You can set this configuration at various levels:

1. Server level, by using the [max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option) (`MAXDOP`) server configuration option.

   **Applies to**: SQL Server

   SQL Server 2019 (15.x) introduced automatic recommendations for setting the `MAXDOP` server configuration option during the installation process. The setup user interface allows you to either accept the recommended settings or enter your own value. For more information, see [Database Engine Configuration - MaxDOP page](https://learn.microsoft.com/en-us/sql/sql-server/install/instance-configuration#maxdop).

1. Workload level, by using the `MAX_DOP` [Resource Governor workload group configuration option](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql).

   **Applies to**: SQL Server

1. Database level, by using the `MAXDOP` [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql).

   **Applies to**: SQL Server, Azure SQL Database, and Azure SQL Managed Instance

1. Query or index statement level, by using the `MAXDOP` [query hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query) or `MAXDOP` index option. For example, you can use the `MAXDOP` option to control, by increasing or reducing, the number of processors dedicated to an online index operation. In this way, you can balance the resources used by an index operation with those of the concurrent users.

   **Applies to**: SQL Server, Azure SQL Database, and Azure SQL Managed Instance

Setting the `max degree of parallelism` option to `0` (default) enables the Database Engine to use all available processors up to a maximum of 64 processors in a parallel plan execution. Although the Database Engine sets a runtime target of 64 logical processors when the `MAXDOP` option is set to `0`, you can manually set a different value if needed. Setting `MAXDOP` to `0` for queries and indexes allows the Database Engine to use all available processors up to a maximum of 64 processors for the given queries or indexes in a parallel plan execution. `MAXDOP` isn't an enforced value for all parallel queries, but rather a tentative target for all queries eligible for parallelism. This means that if not enough worker threads are available at runtime, a query might execute with a lower degree of parallelism than the `MAXDOP` server configuration option.

> **Tip**
> For more information, see [MAXDOP recommendations](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option#recommendations) for guidelines on configuring `MAXDOP` at the server, database, query, or hint level.
