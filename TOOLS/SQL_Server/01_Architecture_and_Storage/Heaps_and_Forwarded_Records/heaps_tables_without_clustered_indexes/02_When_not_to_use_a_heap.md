---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/02_When_not_to_use_a_heap"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Heaps_and_Forwarded_Records"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Heaps (tables without clustered indexes) - When not to use a heap

[← When to use a heap](<01_When_to_use_a_heap.md>) · [Identify heaps →](<03_Identify_heaps.md>) · section 2/4 of [Heaps (tables without clustered indexes)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Heaps are tables without clustered indexes in SQL Server. Learn when to use a heap, when to avoid one, and how to create, rebuild, and identify heaps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Don't use a heap when the data is frequently returned in a sorted order. A clustered index on the sorting column can avoid the sorting operation.  

Don't use a heap when the data is frequently grouped together. Data must be sorted before it's grouped, and a clustered index on the sorting column can avoid the sorting operation.

Don't use a heap when ranges of data are frequently queried from the table. A clustered index on the range column avoids sorting the entire heap.

Don't use a heap when there are no nonclustered indexes and the table is large. The only application for this design is to return the entire table content without a specified order. In a heap, Database Engine reads all rows to find any row.

Don't use a heap if you frequently update the data. If you update a record and the update uses more space in the data pages than it currently uses, the record moves to a data page that has enough free space. This move creates a *forwarded record* pointing to the new location of the data. The **forwarding pointer** is written in the page that held the data previously, to indicate the new physical location. This move introduces fragmentation in the heap. When Database Engine scans a heap, it follows these pointers. This action limits read-ahead performance, and can incur extra I/O, which reduces scan performance.

## Manage heaps

To create a heap, create a table without a clustered index. If a table already has a clustered index, drop the clustered index to return the table to a heap.

To remove a heap, create a clustered index on the heap.

To rebuild a heap to reclaim wasted space:
- Create a clustered index on the heap, and then drop that clustered index.
- Use the `ALTER TABLE ... REBUILD` command to rebuild the heap.

> **Warning**
> Creating or dropping clustered indexes requires rewriting the entire table. If the table has nonclustered indexes, you must recreate all nonclustered indexes whenever you change the clustered index. Therefore, changing from a heap to a clustered index structure or back can take a lot of time and require disk space for reordering data in `tempdb`.
