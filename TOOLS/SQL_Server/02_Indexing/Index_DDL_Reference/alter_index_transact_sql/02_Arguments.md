---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/alter_index_transact_sql/02_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER INDEX (Transact-SQL) - Arguments

[← Syntax](<01_Syntax.md>) · [Remarks →](<03_Remarks.md>) · section 2/13 of [ALTER INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - Modifies an existing table or view index (rowstore, columnstore, or XML) by disabling, rebuilding, or reorganizing the index; or by setting options on the index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *index_name*

The name of the index. Index names must be unique within a table or view but don't have to be unique within a database. Index names must follow the rules of [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

#### ALL

Specifies all indexes associated with the table or view regardless of the index type. Specifying `ALL` causes the statement to fail if one or more indexes are in an offline or read-only filegroup or the specified operation isn't allowed on one or more index types. The following table lists the index operations and disallowed index types.

| Using the keyword `ALL` with this operation | Fails if the table has one or more |
| --- | --- |
| `REBUILD WITH ONLINE = ON` | XML index<br /><br />Spatial index<br /><br />Columnstore index in SQL Server 2017 (14.x) and older versions only. Later versions support online rebuild of columnstore indexes. |
| `REBUILD PARTITION = <partition_number>` | Nonpartitioned index, XML index, spatial index, or disabled index |
| `REORGANIZE` | Indexes with `ALLOW_PAGE_LOCKS` set to `OFF` |
| `REORGANIZE PARTITION = <partition_number>` | Nonpartitioned index, XML index, spatial index, or disabled index |
| `IGNORE_DUP_KEY = ON` | XML index<br /><br />Spatial index<br /><br />Columnstore index |
| `ONLINE = ON` | XML index<br /><br />Spatial index<br /><br />Columnstore index |
| `RESUMABLE = ON` | Resumable indexes not supported with the `ALL` keyword |

If `ALL` is specified with `PARTITION = <partition_number>`, all indexes must be aligned. This means that they're partitioned based on equivalent partition functions. Using `ALL` with `PARTITION` causes all index partitions with the same `<partition_number>` to be rebuilt or reorganized. For more information about partitioned indexes, see [Partitioned tables and indexes](<../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).

For more information about online index operations, see [Guidelines for online index operations](<../../Index_Maintenance/guidelines_for_online_index_operations/_index.md>).

#### *database_name*

The name of the database.

#### *schema_name*

The name of the schema to which the table or view belongs.

#### *table_or_view_name*

The name of the table or view associated with the index. To view index details for a table or view, use the [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) catalog view.

Azure SQL Database supports the three-part name format `<database_name>.<schema_name>.<object_name>` when `<database_name>` is the current database name, or `<database_name>` is `tempdb` and `<object_name>` starts with `#` or `##`. If the schema name is `dbo`, `<schema_name>` can be omitted.

#### REBUILD [ WITH ( \<rebuild_index_option> [ ,... *n* ] ) ]

**Applies to**: SQL Server 2012 (11.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Specifies that the index is rebuilt using the same columns, index type, uniqueness attribute, and sort order. `REBUILD` enables a disabled index. Rebuilding a clustered index doesn't rebuild associated nonclustered indexes unless the keyword `ALL` is specified. If index options aren't specified, the existing index option values in [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) are applied. For any index option whose value doesn't appear in `sys.indexes`, the default indicated in the argument definition of the option applies.

If `ALL` is specified and the underlying table is a heap, the rebuild operation has no effect on the heap. Any nonclustered indexes associated with the table are rebuilt.

The `REBUILD` operation can be minimally logged if the database recovery model is either bulk-logged or simple.

When you rebuild a primary XML index, the underlying user table is unavailable for the duration of the index operation.

For columnstore indexes, the rebuild operation:

- Recompresses all data into the columnstore. Two copies of the columnstore index exist while the rebuild operation is in progress. When the rebuild is finished, Database Engine deletes the original columnstore index.
- Doesn't preserve the column segment order introduced by the `ORDER` clause when creating the index. To rebuild a columnstore index and preserve or introduce a column segment order, use the `CREATE [CLUSTERED] COLUMNSTORE INDEX ... ORDER (...) ... WITH (DROP_EXISTING = ON)` statement. For more information, see [CREATE COLUMNSTORE INDEX](<../../Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/_index.md>) and [Performance tuning with ordered columnstore indexes](<../../Columnstore/Columnstore_Architecture/ordered_columnstore_indexes/_index.md>).

For more information about index maintenance, see [Optimize index maintenance to improve query performance and reduce resource consumption](<../../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>).

#### PARTITION

Specifies that only one partition of an index is rebuilt or reorganized. `PARTITION` can't be specified if *index_name* isn't a partitioned index.

`PARTITION = ALL` rebuilds all partitions.

> **Warning**
> Creating and rebuilding nonaligned indexes on a table with more than 1,000 partitions is possible, but isn't supported. Doing so might cause degraded performance or excessive memory consumption during these operations. Microsoft recommends using only aligned indexes when the number of partitions exceeds 1,000.

- *partition_number*

  The partition number of a partitioned index that is to be rebuilt or reorganized. *partition_number* is a constant expression that can reference variables. These include user-defined type variables or functions and user-defined functions, but can't reference a Transact-SQL statement. *partition_number* must exist or the statement fails.

- *WITH ( <single_partition_rebuild_index_option> )*

  `SORT_IN_TEMPDB`, `MAXDOP`, `DATA_COMPRESSION`, and `XML_COMPRESSION` are the options that can be specified when you rebuild a single partition using the `(PARTITION = partition_number)` syntax. XML indexes can't be specified in a single partition rebuild operation.

#### DISABLE

Marks the index as disabled and unavailable for use by the Database Engine. Any index can be disabled. The index definition of a disabled index remains in the system catalog with no underlying index data. Disabling a clustered index prevents user access to the underlying table data. To enable an index, use `ALTER INDEX REBUILD` or `CREATE INDEX WITH DROP_EXISTING`. For more information, see [Disable indexes and constraints](<../../Index_Maintenance/disable_indexes_and_constraints.md>) and [Enable indexes and constraints](<../../Index_Maintenance/enable_indexes_and_constraints.md>).

#### REORGANIZE a rowstore index

For rowstore indexes, `REORGANIZE` specifies to reorganize the index leaf level. The `REORGANIZE` operation is:

- Always performed online. This means long-term blocking table locks aren't held and queries or updates to the data in the underlying table can continue during the `ALTER INDEX REORGANIZE` transaction.
- Not allowed for a disabled index.
- Not allowed when `ALLOW_PAGE_LOCKS` is set to `OFF`.
- Not rolled back when performed within a transaction and the transaction is rolled back.

> **Note**
> When `ALTER INDEX REORGANIZE` uses explicit transactions (for example, `ALTER INDEX` inside a `BEGIN TRAN ... COMMIT/ROLLBACK`) instead of the default implicit transaction mode, the locking behavior of `REORGANIZE` becomes more restrictive, potentially causing blocking. For more information about implicit transactions, see [SET IMPLICIT_TRANSACTIONS](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-implicit-transactions-transact-sql).

For more information, see [Optimize index maintenance to improve query performance and reduce resource consumption](<../../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>).

#### REORGANIZE WITH ( LOB_COMPACTION = { ON | OFF } )

Applies to rowstore indexes.

- ON

  - Specifies to compact all pages that contain data of these large object (LOB) data types: **image**, **text**, **ntext**, **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **json**, and **xml**. Compacting this data can reduce the data size on disk.
  - For a clustered index, this compacts all LOB columns that are contained in the table.
  - For a nonclustered index, this compacts all LOB columns that are nonkey (included) columns in the index.
  - `REORGANIZE ALL` performs LOB compaction on all indexes. For each index, this compacts all LOB columns in the clustered index, underlying table, or included columns in a nonclustered index.

- OFF

  - Pages that contain large object data aren't compacted.
  - OFF has no effect on a heap.

#### REORGANIZE a columnstore index

For columnstore indexes, `REORGANIZE` compresses each closed delta rowgroup into the columnstore as a compressed rowgroup. The `REORGANIZE` operation is always performed online. This means long-term blocking table locks aren't held and queries or updates to the underlying table can continue during the `ALTER INDEX REORGANIZE` transaction.

For more information, see [Optimize index maintenance to improve query performance and reduce resource consumption](<../../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>).

- `REORGANIZE` isn't required in order to move the closed delta rowgroups into compressed rowgroups. The background tuple-mover (TM) process wakes up periodically to compress the closed delta rowgroups. We recommend using `REORGANIZE` when tuple-mover is falling behind. `REORGANIZE` can compress rowgroups more aggressively.
- To compress all open and closed rowgroups, see the [REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS)](#reorganize-with--compress_all_row_groups---on--off--).

For columnstore indexes in SQL Server 2016 (13.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance, `REORGANIZE` performs the following extra defragmentation optimizations online:

- Physically removes deleted rows from a rowgroup when 10% or more of the rows have been logically deleted. The deleted bytes are reclaimed on the physical media. For example, if a compressed row group of 1 million rows has 100,000 rows deleted, the Database Engine removes the deleted rows and recompresses the rowgroup with 900,000 rows.

- Combines one or more compressed rowgroups to increase rows per rowgroup up to the maximum of 1,048,576 rows. For example, if you bulk import 5 batches of 102,400 rows, you get 5 compressed rowgroups. If you run `REORGANIZE`, these rowgroups get merged into 1 compressed rowgroup with 512,000 rows. This assumes there are no dictionary size or memory limitations.

- For rowgroups in which 10% or more of the rows have been logically deleted, the Database Engine tries to combine this rowgroup with one or more rowgroups. For example, rowgroup 1 is compressed with 500,000 rows and rowgroup 21 is compressed with the maximum of 1,048,576 rows. Rowgroup 21 has 60% of the rows deleted which leaves 409,830 rows. The Database Engine favors combining these two rowgroups to compress a new rowgroup that has 909,830 rows.

#### REORGANIZE WITH ( COMPRESS_ALL_ROW_GROUPS = { ON | OFF } )

Applies to columnstore indexes.

**Applies to:** SQL Server 2016 (13.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

`COMPRESS_ALL_ROW_GROUPS` provides a way to force open or closed delta rowgroups into the columnstore. With this option, it isn't necessary to rebuild the columnstore index to empty the delta rowgroups. Combined with the other remove and merge defragmentation features, this makes it no longer necessary to rebuild a columnstore index in most situations.

- ON

  Forces all rowgroups into the columnstore, regardless of size and state (closed or open).

- OFF

  Forces all closed rowgroups into the columnstore.

For more information, see [Optimize index maintenance to improve query performance and reduce resource consumption](<../../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>).

#### SET ( \<set_index option\> [ ,... *n* ] )

Modifies index options without rebuilding or reorganizing the index. `SET` can't be specified for a disabled index.

#### PAD_INDEX = { ON | OFF }

Specifies index padding. The default is `OFF`.

- ON

  The percentage of free space that is specified by fill factor is applied to the intermediate-level pages of the index. If `FILLFACTOR` isn't specified at the same time `PAD_INDEX` is set to `ON`, the fill factor value in [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) is used.

- OFF

  The intermediate-level pages are filled to near capacity, leaving sufficient space for at least one row of the maximum size the index can have, considering the set of keys on the intermediate pages. This also occurs if `PAD_INDEX` is set to `ON` but fill factor isn't specified.

For more information, see [CREATE INDEX](<../create_index_transact_sql/_index.md>).

#### FILLFACTOR = *fillfactor*

Specifies a percentage that indicates how full the Database Engine should make the leaf level of each index page during index creation or alteration. The value for *fillfactor* must be an integer value from 1 to 100. The default is 0. Fill factor values 0 and 100 are the same in all respects.

An explicit `FILLFACTOR` setting applies only when the index is first created or rebuilt. The Database Engine doesn't dynamically keep the specified percentage of empty space in the pages. For more information, see [CREATE INDEX](<../create_index_transact_sql/02_Arguments.md#fillfactor--fillfactor>).

To view the fill factor setting, use `fill_factor` in `sys.indexes`.

> **Important**
> Creating an index with a `FILLFACTOR` less than 100 increases the amount of storage space the data occupies because the Database Engine redistributes the data according to the fill factor when it creates or rebuilds an index.

#### SORT_IN_TEMPDB = { ON | OFF }

Specifies whether to store temporary sort results in `tempdb`. The default is `OFF` except for Azure SQL Database Hyperscale. For all index build operations in Hyperscale, `SORT_IN_TEMPDB` is always `ON` unless a resumable index build is used. For resumable index builds, `SORT_IN_TEMPDB` is always `OFF`.

- ON

  The intermediate sort results that are used to build the index are stored in `tempdb`. This might reduce the time required to create an index. However, this increases the amount of disk space that is used during the index build.

- OFF

  The intermediate sort results are stored in the same database as the index.

If a sort operation isn't required, or if the sort can be performed in memory, the `SORT_IN_TEMPDB` option is ignored.

For more information, see [SORT_IN_TEMPDB option for indexes](<../../Index_Maintenance/sort_in_tempdb_option_for_indexes/_index.md>).

#### IGNORE_DUP_KEY = { ON | OFF }

Specifies the error response when an insert operation attempts to insert duplicate key values into a unique index. The `IGNORE_DUP_KEY` option applies only to insert operations after the index is created or rebuilt. The default is `OFF`.

- ON

  A warning message occurs when duplicate key values are inserted into a unique index. Only the rows violating the uniqueness constraint aren't inserted.

- OFF

  An error message occurs when duplicate key values are inserted into a unique index. The entire `INSERT` operation is rolled back.

`IGNORE_DUP_KEY` can't be set to `ON` for indexes created on a view, non-unique indexes, XML indexes, spatial indexes, and filtered indexes.

To view the `IGNORE_DUP_KEY` setting for an index, use the `ignore_dup_key` column in the [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) catalog view.

In backward compatible syntax, `WITH IGNORE_DUP_KEY` is equivalent to `WITH IGNORE_DUP_KEY = ON`.

#### STATISTICS_NORECOMPUTE = { ON | OFF }

Disable or enable the automatic statistics update option, `AUTO_STATISTICS_UPDATE`, for the statistics on the index. The default is `OFF`.

- ON

  Automatic statistics updates are disabled after the index is rebuilt.

- OFF

  Automatic statistics updates are enabled after the index is rebuilt.

To restore automatic statistics updating, set the `STATISTICS_NORECOMPUTE` to `OFF`, or execute `UPDATE STATISTICS` without the `NORECOMPUTE` clause.

> **Warning**
> If you disable automatic recomputation of statistics by setting `STATISTICS_NORECOMPUTE = ON`, you might prevent the query optimizer from picking optimal execution plans for queries involving the table.

Setting `STATISTICS_NORECOMPUTE` to `ON` doesn't prevent the update of index statistics that occurs during the index rebuild operation.

#### STATISTICS_INCREMENTAL = { ON | OFF }

**Applies to**: SQL Server 2014 (12.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

When `ON`, the statistics created on the index are per partition statistics. When `OFF`, the existing statistics is dropped and the Database Engine recomputes the statistics. The default is `OFF`.

If per partition statistics aren't supported, the option is ignored and a warning is generated. Incremental statistics aren't supported in the following cases:

- Statistics created with indexes that aren't partition-aligned with the base table
- Statistics created on availability group readable secondary databases
- Statistics created on read-only databases
- Statistics created on filtered indexes
- Statistics created on views
- Statistics created on internal tables
- Statistics created with spatial indexes or XML indexes

#### ONLINE = { ON | OFF }

Specifies whether underlying tables and associated indexes are available for queries and data modification during the index operation. The default is `OFF`.

For an XML index or spatial index, only `ONLINE = OFF` is supported, and if `ONLINE` is set to `ON` an error is raised.

> **Important**
> Online index operations aren't available in every edition of Microsoft SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

- ON

  Long-term table locks are not held for the duration of the index operation. During the main phase of the index operation, only an intent shared (`IS`) lock is held on the source table. This enables queries or updates to the underlying table and indexes to proceed. At the start of the operation, a shared (`S`) lock is held on the source object for a short period of time. At the end of the operation, for a short period of time, a shared (`S`) lock is acquired on the object if a nonclustered index is being created. A schema modification (`Sch-M`) lock is acquired when a clustered index is created or dropped online and when a clustered or nonclustered index is being rebuilt. `ONLINE` can't be set to `ON` when an index is being created on a local temporary table.

  > **Note**
  > You can use the `WAIT_AT_LOW_PRIORITY` option to reduce or avoid blocking during online index operations. For more information, see [WAIT_AT_LOW_PRIORITY with online index operations](#wait-at-low-priority).

- OFF

  Table locks are applied for the duration of the index operation. An offline index operation that creates, rebuilds, or drops a clustered, spatial, or XML index, or rebuilds or drops a nonclustered index, acquires a schema modification (`Sch-M`) lock on the table. This prevents all user access to the underlying table for the duration of the operation. An offline index operation that creates a nonclustered index initially acquires a shared (`S`) lock on the table. This prevents modifications of the underlying table definition, but allows reading and modifying the data in the table while the index build is in progress.

For more information, see [Perform index operations online](<../../Index_Maintenance/perform_index_operations_online.md>) and [Guidelines for online index operations](<../../Index_Maintenance/guidelines_for_online_index_operations/_index.md>).

Indexes, including indexes on global temp tables, can be rebuilt online except for the following cases:

- XML index
- Index on a local temp table
- Initial unique clustered index on a view
- Disabled clustered indexes
- Clustered columnstore indexes in SQL Server 2017 (14.x)) and earlier versions
- Nonclustered columnstore indexes in SQL Server 2016 (13.x)) and earlier versions
- Clustered index, if the underlying table contains LOB data types (**image**, **ntext**, **text**) and spatial data types
- **varchar(max)** and **varbinary(max)** columns can't be part of an index key. In SQL Server (starting with SQL Server 2012 (11.x)), in Azure SQL Database and in Azure SQL Managed Instance, when a table contains **varchar(max)** or **varbinary(max)** columns, a clustered index containing other columns can be built or rebuilt using the `ONLINE` option.

For more information, see [How online index operations work](<../../Index_Maintenance/how_online_index_operations_work/_index.md>).

#### RESUMABLE = { ON | OFF}

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Specifies whether an online index operation is resumable.

- ON

  Index operation is resumable.

- OFF

  Index operation isn't resumable.

#### MAX_DURATION = *time* [ MINUTES ] used with `RESUMABLE = ON` (requires `ONLINE = ON`)

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Specifies for how long, in integer minutes, a resumable index operation is executed before it's paused.

#### ALLOW_ROW_LOCKS = { ON | OFF }

Specifies whether row locks are allowed. The default is `ON`.

- ON

  Row locks are allowed when accessing the index. The Database Engine determines when row locks are used.

- OFF

  Row locks aren't used.

#### ALLOW_PAGE_LOCKS = { ON | OFF }

Specifies whether page locks are allowed. The default is `ON`.

- ON

  Page locks are allowed when you access the index. The Database Engine determines when page locks are used.

- OFF

  Page locks aren't used.

#### OPTIMIZE_FOR_SEQUENTIAL_KEY = { ON | OFF }

**Applies to**: SQL Server 2019 (15.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Specifies whether or not to optimize to avoid last-page insert contention. The default is `OFF`. For more information, see [Sequential keys](<../create_index_transact_sql/10_Sequential_keys.md#sequential-keys>).

#### MAXDOP = max_degree_of_parallelism

Overrides the **max degree of parallelism** configuration option for the index operation. For more information, see [Server configuration: max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option). Use `MAXDOP` to limit the degree of parallelism and the resulting resource consumption for an index build operation.

Although the `MAXDOP` option is syntactically supported for all XML indexes and spatial indexes, `ALTER INDEX` currently uses only a single processor.

*max_degree_of_parallelism* can be:

- 1

  Suppresses parallel plan generation.

- \>1

  Restricts the maximum degree of parallelism used in a parallel index operation to the specified number or less based on the current system workload.

- 0 (default)

  Uses the degree of parallelism specified at the server, database, or workload group level, unless reduced based on the current system workload.

For more information, see [Configure parallel index operations](<../../Index_Maintenance/configure_parallel_index_operations.md>).

> **Note**
> Parallel index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

#### COMPRESSION_DELAY = { 0 | *duration* [ minutes ] }

**Applies to:** SQL Server (starting with SQL Server 2016 (13.x)), Azure SQL Database, and Azure SQL Managed Instance

For a disk-based table with a columnstore index, specifies the minimum number of minutes a delta rowgroup in the closed state must remain in the delta store before the Database Engine can compress it into a compressed rowgroup. Since disk-based tables don't track insert and update times on individual rows, the Database Engine applies this delay only to delta store rowgroups in the closed state.

The default is 0 minutes.

For recommendations on when to use `COMPRESSION_DELAY`, see [Get started with columnstore indexes for real-time operational analytics](<../../Columnstore/Columnstore_Architecture/get_started_with_columnstore_for_real_time_op/_index.md>).

#### DATA_COMPRESSION

Specifies the data compression option for the specified index, partition number, or range of partitions. The options are as follows:

- NONE

  Index or specified partitions aren't compressed. This doesn't apply to columnstore indexes.

- ROW

  Index or specified partitions are compressed by using row compression. This doesn't apply to columnstore indexes.

- PAGE

  Index or specified partitions are compressed by using page compression. This doesn't apply to columnstore indexes.

- COLUMNSTORE

  **Applies to**: SQL Server 2014 (12.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

  Applies only to columnstore indexes, including both nonclustered columnstore and clustered columnstore indexes. Specifying `COLUMNSTORE` removes all other data compression including `COLUMNSTORE_ARCHIVE`.

- COLUMNSTORE_ARCHIVE

  **Applies to**: SQL Server 2014 (12.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

  Applies only to columnstore indexes, including both nonclustered columnstore and clustered columnstore indexes. `COLUMNSTORE_ARCHIVE` further compresses the specified partition to a smaller size. This can be used for archival, or for other situations that require a smaller storage size and can afford more time for storage and retrieval.

For more information about compression, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

#### XML_COMPRESSION

**Applies to**: SQL Server 2022 (16.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Specifies the XML compression option for the specified index that contains one or more **xml** data type columns. The options are as follows:

- ON

  Index or specified partitions are compressed by using XML compression.

- OFF

  Index or specified partitions aren't compressed.

#### ON PARTITIONS ( { \<partition_number_expression> | \<range\> } [ ,...n ] )

Specifies the partitions to which the `DATA_COMPRESSION` or `XML_COMPRESSION` settings apply. If the index isn't partitioned, the `ON PARTITIONS` argument generates an error. If the `ON PARTITIONS` clause isn't provided, the `DATA_COMPRESSION` or `XML_COMPRESSION` option applies to all partitions of a partitioned index.

`<partition_number_expression>` can be specified in the following ways:

- Provide the number for a partition, for example: `ON PARTITIONS (2)`.
- Provide the partition numbers for several individual partitions separated by commas, for example: `ON PARTITIONS (1, 5)`.
- Provide both ranges and individual partitions: `ON PARTITIONS (2, 4, 6 TO 8)`.

`<range>` can be specified as partition numbers separated by the word `TO`, for example: `ON PARTITIONS (6 TO 8)`.

To set different types of data compression for different partitions, specify the `DATA_COMPRESSION` option more than once, for example:

```sql
REBUILD WITH
(
DATA_COMPRESSION = NONE ON PARTITIONS (1),
DATA_COMPRESSION = ROW ON PARTITIONS (2, 4, 6 TO 8),
DATA_COMPRESSION = PAGE ON PARTITIONS (3, 5)
);
```

You can also specify the `XML_COMPRESSION` option more than once, for example:

```sql
REBUILD WITH
(
XML_COMPRESSION = OFF ON PARTITIONS (1),
XML_COMPRESSION = ON ON PARTITIONS (2, 4, 6 TO 8),
XML_COMPRESSION = OFF ON PARTITIONS (3, 5)
);
```

#### RESUME

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Resumes an index operation that is paused manually, because the maximum duration is reached, or because of a failure.

- MAX_DURATION

  Specifies for how long, in integer minutes, a resumable index operation is executed after being resumed before it's paused again.

- WAIT_AT_LOW_PRIORITY

  Resuming an index build operation after a pause has to acquire the necessary locks. `WAIT_AT_LOW_PRIORITY` indicates that the index build operation acquires low priority locks, which allow other operations to proceed while the index build operation is waiting. Omitting the `WAIT_AT_LOW_PRIORITY` option is equivalent to `WAIT_AT_LOW_PRIORITY (MAX_DURATION = 0 minutes, ABORT_AFTER_WAIT = NONE)`. For more information, see [WAIT_AT_LOW_PRIORITY](<_index.md>).

#### PAUSE

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Pauses a resumable index build operation.

#### ABORT

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

Aborts a running or paused index build operation that was started as resumable. You must explicitly execute an `ABORT` command to terminate a resumable index build operation. A failure or a pause in a resumable index operation doesn't terminate its execution; rather, it leaves the operation in an indefinite pause state.
