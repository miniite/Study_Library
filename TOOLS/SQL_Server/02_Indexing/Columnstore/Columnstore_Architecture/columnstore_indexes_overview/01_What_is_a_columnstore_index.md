---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/01_What_is_a_columnstore_index"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes: overview - What is a columnstore index?

[← overview](<_index.md>) · [Why should I use a columnstore index? →](<02_Why_should_I_use_a_columnstore_ind.md>) · section 1/7 of [Columnstore indexes: overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - An overview on columnstore indexes. Columnstore indexes are the standard for storing and querying large data warehousing fact tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A columnstore index is a technology for storing, retrieving, and managing data by using a columnar data format, called a *columnstore*.

### Key terms and concepts

The following key terms and concepts are associated with columnstore indexes.

#### Columnstore

A columnstore is data that's logically organized as a table with rows and columns, and physically stored in a column-wise data format.

#### Rowstore

A rowstore is data that's logically organized as a table with rows and columns, and physically stored in a row-wise data format. This format is the traditional way to store relational table data. In the SQL Server Database Engine, rowstore refers to a table where the underlying data storage format is a heap, a clustered index, or a memory-optimized table.

> **Note**
> In discussions about columnstore indexes, the terms rowstore and columnstore are used to emphasize the format for the data storage.

#### Rowgroup

A rowgroup is a group of rows that are compressed into columnstore format at the same time. A rowgroup usually contains the maximum number of rows per rowgroup, which is 1,048,576 rows.

For high performance and high compression rates, the columnstore index slices the table into rowgroups, and then compresses each rowgroup in a column-wise manner. The number of rows in the rowgroup must be large enough to improve compression rates, and small enough to benefit from in-memory operations.

A rowgroup from where all data has been deleted transitions from COMPRESSED into TOMBSTONE state, and is later removed by a background process named the tuple-mover. For more information about rowgroup statuses, see [sys.dm_db_column_store_row_group_physical_stats (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-column-store-row-group-physical-stats-transact-sql).

> **Tip**
> Having too many small rowgroups decreases the columnstore index quality. Until SQL Server 2017 (14.x), a reorganize operation is required to merge smaller COMPRESSED rowgroups, following an internal threshold policy that determines how to remove deleted rows and combine the compressed rowgroups.  
> Starting with SQL Server 2019 (15.x), a background merge task also works to merge COMPRESSED rowgroups from where a large number of rows has been deleted.  
> After merging smaller rowgroups, the index quality should be improved.

> **Note**
> <a name="bckmergetsk"></a> Starting with SQL Server 2019 (15.x), Azure SQL Database, Azure SQL Managed Instance, and dedicated SQL pools in Azure Synapse Analytics, the tuple-mover is helped by a background merge task that automatically compresses smaller OPEN delta rowgroups that have existed for some time as determined by an internal threshold, or merges COMPRESSED rowgroups from where a large number of rows has been deleted. This improves the columnstore index quality over time.

#### Column segment

A column segment is a column of data from within the rowgroup.

- Each rowgroup contains one column segment for every column in the table.
- Each column segment is compressed together and stored on physical media.
- There's metadata with each segment to allow for fast elimination of segments without reading them.

![Logical diagram of column segment. Each column has one column segment per rowgroup.](<../../../../_media/sql_server_pdw_columnstore_columnsegment_4f8466.png>)

#### Clustered columnstore index

A clustered columnstore index is the physical storage for the entire table.

![Logical diagram of a clustered columnstore index. Includes compressed column segments plus rows in the index, but not in the columnstore.](<../../../../_media/sql_server_pdw_columnstore_physicalstora_bf2eed.gif>)

To reduce fragmentation of the column segments and improve performance, the columnstore index might store some data temporarily into a clustered index called a *deltastore* and a B-tree list of IDs for deleted rows. The deltastore operations are handled behind the scenes. To return the correct query results, the clustered columnstore index combines query results from both the columnstore and the deltastore.

> **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<../../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

#### Delta rowgroup

A delta rowgroup is a clustered B-tree index that's used only with columnstore indexes. It improves columnstore compression and performance by storing rows until the number of rows reaches a threshold (1,048,576 rows) and are then moved into the columnstore.

When a delta rowgroup reaches the maximum number of rows, it transitions from an OPEN to CLOSED state. A background process named the tuple-mover checks for closed row groups. If the process finds a closed rowgroup, it compresses the delta rowgroup and stores it into the columnstore as a COMPRESSED rowgroup.

When a delta rowgroup has been compressed, the existing delta rowgroup transitions into TOMBSTONE state to be removed later by the tuple-mover when there's no reference to it.

For more information about rowgroup statuses, see [sys.dm_db_column_store_row_group_physical_stats (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-column-store-row-group-physical-stats-transact-sql).

> **Note**
> Starting with SQL Server 2019 (15.x), the tuple-mover is helped by a background merge task that automatically compresses smaller OPEN delta rowgroups that have existed for some time as determined by an internal threshold, or merges COMPRESSED rowgroups from where a large number of rows has been deleted. This improves the columnstore index quality over time.

#### Deltastore

Writing to the highly compressed columnstore is an expensive operation. To avoid this cost for small writes, the Database Engine stages rows that arrive in batches too small to compress efficiently in a set of clustered B-tree indexes called the deltastore. A columnstore index can have more than one delta rowgroup, and all of the delta rowgroups are collectively called the deltastore. Rows accumulate in the deltastore until there are enough to compress into a columnstore rowgroup.

Because the deltastore is a B-tree structure rather than compressed columnstore, a query that reads rows from the deltastore traverses the B-tree in addition to scanning the columnstore. This method is slower than reading from the columnstore alone. To return the correct results, the Database Engine combines the rows from the columnstore and the deltastore.

During a large bulk load, most of the rows go directly to the columnstore without passing through the deltastore. Some rows at the end of the bulk load might be too few in number to meet the minimum size of a rowgroup, which is 102,400 rows. As a result, the final rows go to the deltastore instead of the columnstore. For small bulk loads with less than 102,400 rows, all of the rows go directly to the deltastore.

#### Nonclustered columnstore index

A nonclustered columnstore index and a clustered columnstore index function the same. The difference is that a nonclustered index is a secondary index that's created on a rowstore table, but a clustered columnstore index is the primary storage for the entire table.

The nonclustered index contains a copy of part or all of the rows and columns in the underlying table. The index is defined as one or more columns of the table and has an optional condition that filters the rows.

A nonclustered columnstore index enables real-time operational analytics where the OLTP workload uses the underlying clustered index while analytics run concurrently on the columnstore index. For more information, see [Get started with columnstore for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>).

#### Batch mode execution

Batch mode execution is a query processing method that's used to process multiple rows together. Batch mode execution is closely integrated with, and optimized around, the columnstore storage format. Batch mode execution is sometimes known as *vector-based* or *vectorized* execution. Queries on columnstore indexes use batch mode execution, which improves query performance typically by two to four times. For more information, see the [Query processing architecture guide](<../../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes.md#execution-modes>).

<a id="benefits"></a>
