---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/11_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Limitations

[← Index maintenance strategy](<10_Index_maintenance_strategy.md>) · [Examples →](<12_Examples.md>) · section 11/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rowstore indexes with more than 128 extents are rebuilt in two separate phases: logical and physical. In the logical phase, the existing allocation units used by the index are marked for deallocation, the data rows are copied and sorted, then moved to new allocation units created to store the rebuilt index. In the physical phase, the allocation units previously marked for deallocation are physically dropped in short transactions that happen in the background, and don't require many locks. For more information about allocation units, see [Page and extent architecture guide](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>).

The `ALTER INDEX REORGANIZE` statement requires the data file containing the index to have space available, because the operation can only allocate temporary work pages in the same file, not in another file within the same filegroup. Even though the filegroup has free space available, the user can still encounter error 1105: `Could not allocate space for object '###' in database '###' because the '###' filegroup is full. Create disk space by deleting unneeded files, dropping objects in the filegroup, adding additional files to the filegroup, or setting autogrowth on for existing files in the filegroup` during the reorganize operation if a data file is out of space.

An index can't be reorganized when `ALLOW_PAGE_LOCKS` is set to `OFF`.

Up to SQL Server 2017 (14.x), rebuilding a clustered columnstore index is an offline operation. The Database Engine has to acquire an exclusive lock on the table or partition while the rebuild occurs. The data is offline and unavailable during the rebuild even when using `NOLOCK`, read-committed snapshot isolation (RCSI), or snapshot isolation. Starting with SQL Server 2019 (15.x), a clustered columnstore index can be rebuilt using the `ONLINE = ON` option.

> **Warning**
> Creating and rebuilding nonaligned indexes on a table with more than 1,000 partitions is possible, but isn't supported. This can cause degraded performance or excessive memory consumption during these operations. Microsoft recommends using only [aligned indexes](<../../Partitioned_Indexes/partitioned_tables_and_indexes/02_Components_and_concepts.md#aligned-index>) when the number of partitions exceeds 1,000.
