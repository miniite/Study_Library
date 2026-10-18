---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/01_When_to_use_a_heap"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Heaps (tables without clustered indexes) - When to use a heap

[← overview](<_index.md>) · [When not to use a heap →](<02_When_not_to_use_a_heap.md>) · section 1/4 of [Heaps (tables without clustered indexes)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Heaps are tables without clustered indexes in SQL Server. Learn when to use a heap, when to avoid one, and how to create, rebuild, and identify heaps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A heap is ideal for tables that you frequently truncate and reload. The Database Engine optimizes space in a heap by filling the earliest available space.

Consider the following:

- Locating free space in a heap can be costly, especially if many deletes or updates occur.
- Clustered indexes offer steady performance for tables that you don't frequently truncate.

For tables that you regularly truncate or recreate, such as temporary or staging tables, using a heap is often more efficient.

The choice between using a heap and a clustered index can significantly affect your database's performance and efficiency.

When you store a table as a heap, you identify individual rows by reference to an 8-byte row identifier (RID) consisting of the file number, data page number, and slot on the page (FileID:PageID:SlotID). The row ID is a small and efficient structure.

Use heaps as staging tables for large, unordered insert operations. Because heaps don't enforce a strict insertion order, the insert operation is usually faster than an equivalent insert into a clustered index. If you read and process the heap's data into a final destination, consider creating a narrow nonclustered index that covers the search predicate the query uses.

> **Note**
> You retrieve data from a heap in order of data pages, but not necessarily the order in which you inserted data.

You can also use heaps when you always access data through nonclustered indexes and the RID is smaller than a clustered index key.

If a table is a heap and doesn't have any nonclustered indexes, then you must read the entire table (a table scan) to find any row. SQL Server can't seek a RID directly on the heap. This behavior can be acceptable when the table is small.
