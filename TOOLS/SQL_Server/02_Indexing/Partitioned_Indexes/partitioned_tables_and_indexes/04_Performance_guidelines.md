---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/partitioned_tables_and_indexes/04_Performance_guidelines"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partitioned tables and indexes - Performance guidelines

[← Limitations](<03_Limitations.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about table and index partitioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The database engine supports up to 15,000 partitions per table or index. However, using a large number of partitions has implications on memory, partitioned index operations, DBCC commands, schema modification, and query performance. This section describes the performance implications of designs that involve a large number of partitions and provides workarounds as needed.

> **Warning**
> If your design uses many hundreds or thousands of partitions per table or index, make sure that you understand the performance implications, test and validate critical usage scenarios, and have a plan for addressing any performance impact.
>
> Avoid designs with the number of partitions in many hundreds or thousands unless strictly necessary.

### Memory usage and guidelines

We recommend that you use at least 16 GB of RAM if a large number of partitions are in use. If the system doesn't have enough memory, Data Manipulation Language (DML) statements, Data Definition Language (DDL) statements, and other operations can fail due to insufficient memory. Systems with 16 GB of RAM that run many memory-intensive processes might run out of memory on operations that run on a large number of partitions. Therefore, the more memory you have over 16 GB, the less likely you'll encounter performance and memory issues.

Memory limitations can affect the performance or ability of the database engine to build a partitioned index. This is especially the case when the index isn't aligned with its base table or isn't aligned with its clustered index.

In SQL Server and Azure SQL Managed Instance, you can increase the `index create memory (KB)` Server Configuration Option. For more information, see [Server configuration: index create memory](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-index-create-memory-server-configuration-option).

For Azure SQL Database, consider temporarily or permanently increasing the compute size of the database to obtain more memory.

### Partitioned index operations

Creating and rebuilding [nonaligned indexes](#nonaligned-index) on a table with more than 1,000 partitions might be possible, but isn't supported. Doing so might cause degraded performance or excessive memory consumption during these operations.

Creating and rebuilding [aligned indexes](#aligned-index) could take longer to execute as the number of partitions increases. We recommend that you don't run multiple create and rebuild index commands at the same time as you might run into performance and memory issues.

When the database engine performs sorting to build partitioned indexes, it first builds one sort table for each partition. It then builds the sort tables either in the respective filegroup of each partition, or in `tempdb` if the `SORT_IN_TEMPDB` index option is specified. Each sort table requires a minimum amount of memory to build. When you're building a partitioned index that is aligned with its base table, sort tables are built one at a time, using less memory. However, when you're building a nonaligned partitioned index, the sort tables are built at the same time. As a result, there must be sufficient memory to handle these concurrent sorts. The larger the number of partitions, the more memory required. The minimum size for each sort table, for each partition, is 40 pages, with 8 kilobytes per page. For example, a nonaligned partitioned index with 100 partitions requires sufficient memory to serially sort 4,000 (40 * 100) pages at the same time. If this memory is available, the build operation succeeds, but performance might suffer. If this memory isn't available, the build operation fails. Alternatively, an aligned partitioned index with 100 partitions requires only sufficient memory to sort 40 pages, because the sorts aren't performed at the same time.

For both aligned and nonaligned indexes, the memory requirement can be greater if the database engine is using query parallelism in the index build operation. The greater the degree of parallelism (DOP), the higher the memory requirement. For example, if the database engine sets DOP to 4, a nonaligned partitioned index with 100 partitions requires sufficient memory for four processors to sort 4,000 pages at the same time, or 16,000 pages. If the partitioned index is aligned, the memory requirement is reduced to four processors sorting 40 pages, or 160 (4 * 40) pages. You can use the [MAXDOP](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>) index option to reduce the degree of parallelism as a workaround, at the expense of a potentially longer index build time.

### DBCC commands

With a larger number of partitions, DBCC commands such as [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql) and [DBCC CHECKTABLE](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checktable-transact-sql) could take longer to execute as the number of partitions increases.

### Queries

After partitioning a table or index, queries that use partition elimination can have comparable or improved performance. Queries that don't use partition elimination could take longer to execute as the number of partitions increases.

For example, assume a table has 100 million rows and columns `A` and `B`.

- In scenario 1, the table is divided into 1,000 partitions on column `A`.
- In scenario 2, the table is divided into 10,000 partitions on column `A`.

A query on the table that has a `WHERE` clause filtering on column `A` will perform partition elimination and scan a subset of all partitions. That same query might run faster in scenario 2 as there are fewer rows to scan in a partition. A query that has a `WHERE` clause filtering on column B will scan all partitions. The query might run faster in scenario 1 than in scenario 2 as there are fewer partitions to scan.

Queries that use `TOP`, `MAX`, or `MIN` on columns other than the partitioning column might experience reduced performance with partitioning because all partitions must be evaluated.

Similarly, a query that performs a single-row seek or a small range scan takes longer against a partitioned table than against a nonpartitioned table if query predicate doesn't include the partitioning column, because it will need to perform as many seeks or scans as there are partitions. For this reason, partitioning rarely improves performance in OLTP systems where such queries are common.

If you frequently run queries that involve an equijoin between two or more partitioned tables, their partitioning columns should be the same as the columns on which the tables are joined. Additionally, the tables, or their indexes, should be collocated. This means that they either use the same named partition function, or they use different partition functions that are essentially the same, in that they:

- Have the same number of parameters that are used for partitioning, and the corresponding parameters are the same data types.
- Define the same number of partitions.
- Define the same boundary values for partitions.

In this way, the query optimizer can process the join faster, because the join processes data from pairs of collocated partitions. If a query joins two tables that aren't collocated or aren't partitioned on the join field, the presence of partitions might actually slow down query processing instead of accelerate it.

You might find it useful to use `$PARTITION` in some queries. For more information, see [$PARTITION](https://learn.microsoft.com/en-us/sql/t-sql/functions/partition-transact-sql).

For more information about partition handling in query processing, including parallel query execution strategy for partitioned tables and indexes, and extra best practices, see [Query Processing Enhancements on Partitioned Tables and Indexes](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>).

## Statistics computation during partitioned index operations

When a nonpartitioned index is created or rebuilt, the database engine also creates statistics on the index by scanning all rows in the index. However, when a partitioned index is created or rebuilt, statistics are created using the default sampling algorithm.

To create or update statistics on partitioned indexes by scanning a larger sample or all the rows in the table, use `CREATE STATISTICS` or `UPDATE STATISTICS` with the `SAMPLE` or `FULLSCAN` clauses.
