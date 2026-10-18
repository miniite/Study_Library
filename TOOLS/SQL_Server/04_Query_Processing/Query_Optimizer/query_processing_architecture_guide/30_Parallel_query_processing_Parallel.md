---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/30_Parallel_query_processing_Parallel"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Parallel query processing - Parallel index operations

[← Parallel query processing - Parallel query example](<29_Parallel_query_processing_Parallel.md>) · [Distributed query architecture →](<31_Distributed_query_architecture.md>) · section 30/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query plans for index operations that create or rebuild an index, or drop a clustered index, can support parallel, multithreaded operations on computers that have multiple processors.

> **Note**
> Parallel index operations are only available in Enterprise edition.

Database Engine uses the same algorithms to determine the degree of parallelism (the total number of separate worker threads to run) for index operations as it does for other queries. The [max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option) server configuration option sets the maximum degree of parallelism for an index operation. You can override the `max degree of parallelism` value for individual index operations by setting the `MAXDOP` index option in the `CREATE INDEX`, `ALTER INDEX`, `DROP INDEX`, and `ALTER TABLE` statements.

When the SQL Server Database Engine builds an index execution plan, the number of parallel operations is set to the lowest value from among these values:

- The number of processors, or CPUs, in the computer.
- The number specified in the `max degree of parallelism` server configuration option.
- The number of CPUs that aren't already over a threshold of work performed for SQL Server worker threads.

For example, on a computer that has eight CPUs, but where `max degree of parallelism` is set to `6`, the index operation uses no more than six parallel worker threads. If five of the CPUs in the computer exceed the threshold of SQL Server work when an index execution plan is built, the execution plan specifies only three parallel worker threads.

The main phases of a parallel index operation include:

- A coordinating worker thread quickly and randomly scans the table to estimate the distribution of the index keys. The coordinating worker thread establishes the key boundaries that create a number of key ranges equal to the degree of parallel operations, where each key range is estimated to cover similar numbers of rows. For example, if there are four million rows in the table and the degree of parallelism is 4, the coordinating worker thread determines the key values that delimit four sets of rows with 1 million rows in each set. If the coordinating worker thread can't establish enough key ranges to use all CPUs, it reduces the degree of parallelism accordingly.
- The coordinating worker thread dispatches a number of worker threads equal to the degree of parallel operations and waits for these worker threads to complete their work. Each worker thread scans the base table using a filter that retrieves only rows with key values within the range assigned to the worker thread. Each worker thread builds an index structure for the rows in its key range. In the case of a partitioned index, each worker thread builds a specified number of partitions. Partitions aren't shared among worker threads.
- After all the parallel worker threads complete, the coordinating worker thread connects the index subunits into a single index. This phase applies only to offline index operations.

Individual `CREATE TABLE` or `ALTER TABLE` statements can have multiple constraints that require creating an index. These multiple index creation operations are performed in series, although each individual index creation operation might be a parallel operation on a computer that has multiple CPUs.
