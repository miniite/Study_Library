---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/12_Columnstore_index_architecture"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Columnstore index architecture

[← Filtered index design guidelines](<11_Filtered_index_design_guidelines.md>) · [Memory-optimized hash index design guidelines →](<13_Memory_optimized_hash_index_design.md>) · section 12/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *columnstore index* uses a columnar data format called *columnstore* to store, retrieve, and manage data. This section describes the storage formats and internal structures used by columnstore indexes.

For an overview of columnstore concepts and use cases, see [Columnstore indexes: overview](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>). For version information and new features, see [What's new in columnstore indexes](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/_index.md>).

### Data storage uses columnstore and rowstore

Columnstore indexes use both **columnstore** and **rowstore** storage. Most data is stored in columnstore format, where data is compressed and uncompressed as columns. There's no need to uncompress other values in each row that aren't requested by the query. This design makes it fast to scan an entire column of a large table.

Writing to the highly compressed columnstore is expensive, so rows that arrive in batches too small to compress efficiently are staged first in a B-tree structure called the **deltastore**. The deltastore is made up of one or more **delta rowgroups**, which accumulate rows until there are enough to compress into the columnstore.

![Diagram of a clustered columnstore index.](<../../../_media/physical_storage_b5e079.png>)

For more information, including definitions and storage behavior, see [Columnstore indexes: overview](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/01_What_is_a_columnstore_index.md#key-terms-and-concepts>).

### Operations are performed on rowgroups and column segments

The columnstore index groups rows into manageable units called **rowgroups**. Each rowgroup contains one **column segment** for every column in the table.

![Diagram of a clustered columnstore column segment.](<../../../_media/column_segment_ed665e.png>)

The Database Engine performs these operations on rowgroups:

- Compresses rowgroups into the columnstore. Compression is performed on each column segment within a rowgroup.

- Merges rowgroups during an `ALTER INDEX ... REORGANIZE` operation, including removal of deleted data.

- Recreates all rowgroups during an `ALTER INDEX ... REBUILD` operation.

- Reports on rowgroup health and fragmentation in the dynamic management views (DMVs).

### Small loads and inserts go to the deltastore

A columnstore index improves columnstore compression and performance by compressing at least 102,400 rows at a time into the columnstore index. To compress rows in bulk, the columnstore index accumulates small loads and inserts in the deltastore. The deltastore operations are handled in the background. To return query results, the clustered columnstore index combines query results from both the columnstore and the deltastore.

Rows go to the deltastore when they are:

- Inserted with the `INSERT INTO ... VALUES` statement.

- At the end of a bulk load, and they number less than 102,400.

- Updated. Each update is implemented as a delete and an insert.

The deltastore also stores a list of IDs for deleted rows that have been marked as deleted but not yet physically deleted from the columnstore.

### When delta rowgroups are full, they get compressed into the columnstore

Clustered columnstore indexes collect up to 1,048,576 rows in each delta rowgroup before compressing the rowgroup into the columnstore. This improves the compression of the columnstore index. When a delta rowgroup reaches the maximum number of rows, it transitions from an `OPEN` to `CLOSED` state. A background process named the tuple-mover checks for closed row groups. If the process finds a closed rowgroup, it compresses the rowgroup and stores it into the columnstore.

When a delta rowgroup has been compressed, the existing delta rowgroup transitions into `TOMBSTONE` state to be removed later by the tuple-mover when there's no reference to it, and the new compressed rowgroup is marked as `COMPRESSED`.

For more information about rowgroup statuses, see [sys.dm_db_column_store_row_group_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-column-store-row-group-physical-stats-transact-sql).

You can force delta rowgroups into the columnstore by using [ALTER INDEX](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>) to rebuild or reorganize the index. If there's memory pressure during compression, the columnstore index might reduce the number of rows in the compressed rowgroup.

### Each table partition has its own rowgroups and delta rowgroups

The concept of partitioning is the same in a clustered index, a heap, and a columnstore index. Partitioning a table divides the table into smaller groups of rows according to a range of column values. It's often used for managing the data. For example, you could create a partition for each year of data, and then use partition switching to archive old data to less expensive storage.

Rowgroups are always defined within a table partition. When a columnstore index is partitioned, each partition has its own compressed rowgroups and delta rowgroups. A nonpartitioned table contains one partition.

> **Tip**
> Consider using table partitioning if there's a need to remove data from the columnstore. Switching out and truncating partitions that aren't needed anymore is an efficient strategy to delete data without introducing fragmentation in the columnstore.

### Each partition can have multiple delta rowgroups

Each partition can have more than one delta rowgroups. When the columnstore index needs to add data to a delta rowgroup and the delta rowgroup is locked by another transaction, the columnstore index tries to obtain a lock on a different delta rowgroup. If there are no delta rowgroups available, the columnstore index creates a new delta rowgroup. For example, a table with 10 partitions could easily have 20 or more delta rowgroups.

### Combine columnstore and rowstore indexes on the same table

A rowstore table can have one *nonclustered columnstore index*. By default, the index contains all rows for the columns included in the index definition. You can use a supported filter predicate to include only a subset of the rows. The index requires additional storage and adds maintenance overhead for data modifications, although columnstore compression typically makes it smaller than the same data stored in rowstore format. Changes to the rowstore table are automatically reflected in the columnstore index. This configuration allows analytical queries to use the columnstore index while OLTP workloads access the underlying rowstore table.

You can have *one or more nonclustered rowstore indexes on a clustered columnstore table*. By doing this, you can perform efficient index seeks on the table's data. You can also enforce uniqueness on a clustered columnstore table by creating a nonclustered `UNIQUE` constraint.

For more information, see [Columnstore indexes - design guidance](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_design_guidance/_index.md>).

### Nonclustered columnstore performance considerations

The nonclustered columnstore index definition supports using a filtered condition. To minimize the performance effect of adding a columnstore index, use a filter expression to create a nonclustered columnstore index on only the subset of data required for analytics.

A memory-optimized table can have one columnstore index. You can create it when the table is created or add it later with [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql).

For more information, see [Columnstore indexes - query performance](<../../Columnstore/Batch_Mode_Execution/columnstore_indexes_query_performance/_index.md>).

<a id="hash_index"></a>
