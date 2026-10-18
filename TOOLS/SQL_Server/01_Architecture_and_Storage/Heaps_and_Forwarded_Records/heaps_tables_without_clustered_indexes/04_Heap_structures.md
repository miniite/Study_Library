---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/04_Heap_structures"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Heaps (tables without clustered indexes) - Heap structures

[← Identify heaps](<03_Identify_heaps.md>) · [overview ↑](<_index.md>) · section 4/4 of [Heaps (tables without clustered indexes)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Heaps are tables without clustered indexes in SQL Server. Learn when to use a heap, when to avoid one, and how to create, rebuild, and identify heaps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A heap is a table without a clustered index. Heaps have one row in [sys.partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-partitions-transact-sql), with `index_id = 0` for each partition used by the heap. By default, a heap has a single partition. When a heap has multiple partitions, each partition has a heap structure that contains the data for that specific partition. For example, if a heap has four partitions, there are four heap structures; one in each partition.

Depending on the data types in the heap, each heap structure has one or more allocation units to store and manage the data for a specific partition. At a minimum, each heap has one `IN_ROW_DATA` allocation unit per partition. The heap structure also has one `LOB_DATA` allocation unit per partition, if it contains large object (LOB) columns. It also has one `ROW_OVERFLOW_DATA` allocation unit per partition, if it contains variable length columns that exceed the 8,060 byte row size limit.

The column `first_iam_page` in the `sys.system_internals_allocation_units` system view points to the first Index Allocation Map (IAM) page in the chain of IAM pages that manage the space allocated to the heap in a specific partition. SQL Server uses the IAM pages to move through the heap. The data pages and the rows within them aren't in any specific order and aren't linked. The only logical connection between data pages is the information recorded in the IAM pages.

> **Important**
> The `sys.system_internals_allocation_units` system view is reserved for internal use only. Future compatibility isn't guaranteed.

You can perform table scans or serial reads of a heap by scanning the IAM pages to find the extents that hold pages for the heap. Because the IAM represents extents in the same order that they exist in the data files, this structure means that serial heap scans progress sequentially through each file. Using the IAM pages to set the scan sequence also means that rows from the heap aren't typically returned in the order in which they were inserted.

The following illustration shows how the SQL Server Database Engine uses IAM pages to retrieve data rows in a single partition heap.

![Diagram of an IAM heap.](<../../../_media/iam_heap_5442ee.png>)

## Related content

- [CREATE INDEX (Transact-SQL)](<../../../02_Indexing/Index_DDL_Reference/create_index_transact_sql/_index.md>)
- [DROP INDEX (Transact-SQL)](<../../../02_Indexing/Index_DDL_Reference/drop_index_transact_sql/_index.md>)
- [Clustered and nonclustered indexes](<../../../02_Indexing/Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>)
