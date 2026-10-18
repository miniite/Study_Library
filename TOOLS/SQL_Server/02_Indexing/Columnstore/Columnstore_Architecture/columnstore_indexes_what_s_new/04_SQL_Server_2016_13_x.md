---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/04_SQL_Server_2016_13_x"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in columnstore indexes - SQL Server 2016 (13.x)

[← SQL Server 2022 (16.x)](<03_SQL_Server_2022_16_x.md>) · [SQL Server 2014 (12.x) →](<05_SQL_Server_2014_12_x.md>) · section 4/7 of [What's new in columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - This article explains features by version and the latest new features of SQL Server columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2016 (13.x) adds key enhancements to improve the performance and flexibility of columnstore indexes. These improvements enhance data warehousing scenarios and enable real-time operational analytics.

### Functional

- A rowstore table can have one updateable nonclustered columnstore index. Previously, the nonclustered columnstore index was read-only.

- The nonclustered columnstore index definition supports using a filtered condition. To minimize the performance impact of adding a columnstore index on an OLTP table, use a filtered condition to create a nonclustered columnstore index on only the cold data of your operational workload.

- An in-memory table can have one columnstore index. You can create it when the table is created or add it later with [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql). Previously, only a disk-based table could have a columnstore index.

- A clustered columnstore index can have one or more nonclustered rowstore indexes. Previously, the columnstore index didn't support nonclustered indexes. SQL Server automatically maintains the nonclustered indexes for DML operations.

- Support for primary keys and foreign keys by using a B-tree index to enforce these constraints on a clustered columnstore index.

- Columnstore indexes have a compression delay option that minimizes the impact of the transactional workload on real-time operational analytics. This option allows for frequently changing rows to stabilize before compressing them into the columnstore. For details, see [CREATE COLUMNSTORE INDEX](<../create_columnstore_index_transact_sql/_index.md>) and [Get started with columnstore indexes for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>).

### Performance for database compatibility level 120 or 130

- Columnstore indexes support read committed snapshot isolation level (RCSI) and snapshot isolation (SI). This enables transactional consistent analytics queries with no locks.

- Columnstore supports index defragmentation by removing deleted rows without the need to explicitly rebuild the index. The `ALTER INDEX ... REORGANIZE` statement removes deleted rows, based on an internally defined policy, from the columnstore as an online operation

- Columnstore indexes can be access on an Always On readable secondary replica. You can improve performance for operational analytics by offloading analytics queries to an Always On secondary replica.

- Aggregate Pushdown computes the aggregate functions `MIN`, `MAX`, `SUM`, `COUNT`, and `AVG` during table scans when the data type uses no more than 8 bytes, and isn't a string data type. Aggregate pushdown is supported with or without `GROUP BY` clause for both clustered columnstore indexes and nonclustered columnstore indexes. On SQL Server, this enhancement is reserved for Enterprise edition.

- String Predicate pushdown speeds up queries that compare strings of type **varchar**/**char** or **nvarchar**/**nchar**. This applies to the common comparison operators and includes operators such as `LIKE` that use bitmap filters. This works with all supported collations. On SQL Server, this enhancement is reserved for Enterprise edition.

- Enhancements for batch mode operations by leveraging vector based hardware capabilities. The Database Engine detects the level of CPU support for AVX 2 (Advanced Vector Extensions) and SSE 4 (Streaming SIMD Extensions 4) hardware extensions, and uses them if supported. On SQL Server, this enhancement is reserved for Enterprise edition.

### Performance for database compatibility level 130

- New batch mode execution support for queries using any of these operations:
  - `SORT`
  - Aggregates with multiple distinct functions. Some examples: `COUNT/COUNT`, `AVG/SUM`, `CHECKSUM_AGG`, `STDEV/STDEVP`
  - Window aggregate functions: `COUNT`, `COUNT_BIG`, `SUM`, `AVG`, `MIN`, `MAX`, and `CLR`
  - Window user-defined aggregates: `CHECKSUM_AGG`, `STDEV`, `STDEVP`, `VAR`, `VARP`, and `GROUPING`
  - Window aggregate analytic functions: `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `PERCENTILE_CONT`, `PERCENTILE_DISC`, `CUME_DIST`, and `PERCENT_RANK`

- Single-threaded queries running under `MAXDOP 1` or with a serial query plan execute in batch mode. Previously, only multi-threaded queries ran with batch execution.

- Memory optimized table queries can have parallel plans in SQL InterOp mode both when accessing data in rowstore or in columnstore index.

### Supportability

These system views are new for columnstore:

- [sys.column_store_row_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-row-groups-transact-sql)
- [sys.dm_column_store_object_pool](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-column-store-object-pool-transact-sql)
- [sys.dm_db_column_store_row_group_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-column-store-row-group-operational-stats-transact-sql)
- [sys.dm_db_column_store_row_group_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-column-store-row-group-physical-stats-transact-sql)
- [sys.dm_db_index_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-operational-stats-transact-sql)
- [sys.dm_db_index_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-physical-stats-transact-sql)
- [sys.internal_partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-internal-partitions-transact-sql)

These in-memory OLTP-based DMVs contain updates for columnstore:

- [sys.dm_db_xtp_hash_index_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-hash-index-stats-transact-sql)
- [sys.dm_db_xtp_index_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-index-stats-transact-sql)
- [sys.dm_db_xtp_memory_consumers](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-memory-consumers-transact-sql)
- [sys.dm_db_xtp_nonclustered_index_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-nonclustered-index-stats-transact-sql)
- [sys.dm_db_xtp_object_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-object-stats-transact-sql)
- [sys.dm_db_xtp_table_memory_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-table-memory-stats-transact-sql)

### Limitations

- For in-memory tables, a columnstore index must include all the columns; the columnstore index can't have a filtered condition.
- For in-memory tables, queries on columnstore indexes run only in interop mode, and not in the native compilation mode. Parallel execution is supported.

### Known issues

**Applies to**: SQL Server 2022 (16.x) and older versions, Azure SQL Managed Instance<sup>2022</sup>

- Data pages used by LOB columns (**varbinary(max)**, **varchar(max)**, and **nvarchar(max)**) in compressed columnstore segments can't be moved by `DBCC SHRINKDATABASE` and `DBCC SHRINKFILE`. This issue is resolved in SQL Server 2025 (17.x).
