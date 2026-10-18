---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/01_Concepts_index_fragmentation_and_p"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Concepts: index fragmentation and page density

[← overview](<_index.md>) · [Index maintenance methods: reorganize and rebuild →](<02_Index_maintenance_methods_reorgani.md>) · section 1/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

What is **index fragmentation** and how it affects performance:

- In B-tree (rowstore) indexes, fragmentation exists when indexes have pages in which the logical ordering within the index, based on the key values of the index, doesn't match the physical ordering of index pages.

  > **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

- The Database Engine automatically modifies indexes whenever insert, update, or delete operations are made to the underlying data. For example, the addition of rows in a table can cause existing pages in [rowstore indexes](<../../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>) to split, making room for the insertion of new rows. Over time these modifications can cause the data in the index to become scattered in the database (fragmented).
- For queries that read many pages using full or range index scans, heavily fragmented indexes can degrade query performance when additional I/O is required to read the data. Instead of a few large I/O requests, the query would require many small I/O requests to read the same amount of data.
- When the storage subsystem provides better sequential I/O performance than random I/O performance, index fragmentation can degrade performance because more random I/O is required to read fragmented indexes.

What is **page density** (also known as page fullness) and how it affects performance:

- Each [page](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/01_Pages.md#pages>) in the database can contain a variable number of rows. If rows take all space on a page, page density is 100%. If a page is empty, page density is 0%. If a page with 100% density is split in two pages to accommodate a new row, the density of the two new pages is approximately 50%.
- When page density is low, more pages are required to store the same amount of data. This means that more I/O is necessary to read and write this data, and more memory is necessary to cache this data. When memory is limited, fewer pages required by a query are cached, causing even more disk I/O. Consequently, low page density negatively affects performance.
- When Database Engine adds rows to a page during index creation, rebuild, or reorganization, it doesn't fill the page fully if the [fill factor](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>) for the index is set to a value other than 100 (or 0, which is equivalent in this context). This causes lower page density, and similarly adds I/O overhead and negatively affects performance.
- Low page density can increase the number of intermediate B-tree levels. This moderately increases CPU and I/O cost of finding leaf level pages in index scans and seeks.
- When the Query Optimizer compiles a query plan, it considers the cost of I/O needed to read the data required by the query. With low page density, there are more pages to read, therefore the cost of I/O is higher. This can affect query plan choice. For example, as page density decreases over time due to page splits, the optimizer can compile a different plan for the same query, with a different performance and resource consumption profile.

> **Tip**
> In many workloads, increasing page density results in a greater positive performance impact than reducing fragmentation.
>
> To avoid lowering page density unnecessarily, Microsoft doesn't recommend setting fill factor to values other than 100 or 0, except in certain cases for indexes experiencing a high number of [page splits](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md#page-splits>). For example, this can occur in frequently modified indexes with the leading column that contains nonsequential GUID values.

### Measure index fragmentation and page density

Both fragmentation and page density are among the factors to consider when deciding whether to perform index maintenance, and which maintenance method to use.

Fragmentation is defined differently for [rowstore](<../../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>) and [columnstore](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>) indexes. For rowstore indexes, [sys.dm_db_index_physical_stats()](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-physical-stats-transact-sql) lets you determine fragmentation and page density in a specific index or in multiple indexes. For partitioned indexes, `sys.dm_db_index_physical_stats()` provides this information for each partition.

The result set returned by `sys.dm_db_index_physical_stats` includes the following columns:

| Column | Description |
| --- | --- |
| `avg_fragmentation_in_percent` | Logical fragmentation (out-of-order pages in the index). |
| `avg_page_space_used_in_percent` | Average page density. |

For compressed row groups in columnstore indexes, fragmentation is defined as the ratio of deleted rows to total rows, expressed as a percentage. [sys.dm_db_column_store_row_group_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-column-store-row-group-physical-stats-transact-sql) lets you determine the number of total and deleted rows per row group in a specific index, all indexes on a table, or all indexes in a database.

The result set returned by `sys.dm_db_column_store_row_group_physical_stats` includes the following columns:

| Column | Description |
| --- | --- |
| `total_rows` | Number of rows physically stored in the row group. For compressed row groups, this includes the rows that are marked as deleted. |
| `deleted_rows` | Number of rows physically stored in a compressed row group that are marked for deletion. 0 for row groups that are in delta store. |

Compressed row group fragmentation in a columnstore index can be computed using this formula:

```sql
100.0 * (ISNULL(total_stored_deleted_rows, 0)) / NULLIF(total_rows, 0)
```

To determine the total number of physically stored deleted rows for a nonclustered columnstore index, add the values in the `deleted_rows` column in `sys.dm_db_column_store_row_group_physical_stats` to the value in the `rows` column in [sys.internal_partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-internal-partitions-transact-sql) for the internal object type `COLUMN_STORE_DELETE_BUFFER` and the same object, index, and partition. For an example, see [Check the fragmentation of a columnstore index](#check-the-fragmentation-of-a-columnstore-index).

> **Tip**
> For both rowstore and columnstore indexes, review index or heap fragmentation and page density after a large number of rows is deleted or updated. For heaps, if there are frequent updates, review fragmentation periodically to avoid proliferation of forwarding records. For more information about heaps, see [Heaps (Tables without Clustered Indexes)](<../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/04_Heap_structures.md#heap-structures>).

See [Examples](#examples) for sample queries to determine fragmentation and page density.
