---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/06_Index_maintenance_methods_reorgani"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Index maintenance methods: reorganize and rebuild - Considerations specific to rebuilding and reorganizing rowstore indexes

[← Index maintenance methods: reorganize and rebuild - Automatic index and statistics management](<05_Index_maintenance_methods_reorgani.md>) · [Index maintenance methods: reorganize and rebuild - Considerations specific to rebuilding a columnstore index →](<07_Index_maintenance_methods_reorgani.md>) · section 6/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following scenarios cause all rowstore nonclustered indexes on a table to be automatically rebuilt:

- Creating a clustered index on a table, including recreating the clustered index with a different key using `CREATE CLUSTERED INDEX ... WITH (DROP_EXISTING = ON)`
- Dropping a clustered index, which causes the table to be stored as a heap

The following scenarios don't automatically rebuild all rowstore nonclustered indexes on the same table:

- Rebuilding a clustered index
- Changing the clustered index storage, such as applying a partitioning scheme or moving the clustered index to a different filegroup

> **Important**
> An index can't be reorganized or rebuilt if the filegroup on which it's located is offline or read-only. When the keyword ALL is specified and one or more indexes are on an offline or read-only filegroup, the statement fails.
>
> While an index rebuild occurs, the physical media must have enough space to store two copies of the index. When the rebuild is finished, the Database Engine deletes the original index.

When `ALL` is specified with the `ALTER INDEX ... REORGANIZE` statement, clustered, nonclustered, and XML indexes on the table are reorganized.

Rebuilding or reorganizing small rowstore indexes usually doesn't reduce fragmentation. Up to, and including, SQL Server 2014 (12.x), the SQL Server Database Engine allocates space using mixed extents. Therefore, pages of small indexes are sometimes stored on mixed extents, which implicitly makes such indexes fragmented. Mixed extents are shared by up to eight objects, so the fragmentation in a small index might not be reduced after reorganizing or rebuilding it.
