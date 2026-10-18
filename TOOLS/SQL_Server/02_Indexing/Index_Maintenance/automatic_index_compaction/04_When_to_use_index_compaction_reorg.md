---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/04_When_to_use_index_compaction_reorg"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - When to use index compaction, reorganization, or rebuild

[← How it works](<03_How_it_works.md>) · [Page density and index fragmentation →](<05_Page_density_and_index_fragmentati.md>) · section 4/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following differences between index maintenance operations:

| Considerations | Recommendations |
| --- | --- |
| Compaction occurs continuously and with minimal overhead as long as data in the database is modified. | You don't need to set up, monitor, and maintain index maintenance jobs to gain the benefits that these jobs might provide. |
| Unlike index reorganization and rebuild which process all pages, the compaction process only considers data pages modified by the `INSERT`, `UPDATE`, `DELETE`, or `MERGE` statements after you enable automatic index compaction. | If the page density for an index is already low, consider running a one-time index reorganization or index rebuild to increase it. This one-time operation is an extra optimization to increase page density right away. From that point on, automatic compaction keeps indexes compact without any user action. |
| Each index rebuild operation requires a substantial free space in the data files, commonly equal to the size of the index or partition being rebuilt. | You don't need to allocate free space in data files for automatic index compaction or for index reorganization. |
| Unlike index rebuild or index reorganization, compaction doesn't reduce index fragmentation. | Increased page density after compaction is more important than index fragmentation. For most workloads, a higher index fragmentation doesn't affect query performance or resource consumption. |
| Unlike index reorganization, compaction or rebuild don't compact LOB data. | If you delete a large amount of LOB data (stored in columns with data types such as **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **xml**, or **json**) consider running a one-time index reorganization with `LOB_COMPACTION = ON`. |
| Compaction and reorganization are not available for [heap tables](<../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/_index.md>) (though both operations are available for nonclustered indexes on heaps). | Consider `ALTER TABLE ... REBUILD` for heaps with low page density or a large number of forwarding pointers. |
| When the fill factor for an index is less than 100 percent but the amount of data on a page exceeds the fill factor, neither index compaction nor reorganization moves rows away from the page. An index rebuild creates new pages and fills them according to the fill factor. | For most workloads, a higher page density is preferred. Workloads that require a lower fill factor to reduce page splits might benefit from an occasional index rebuild. The rebuild creates pages with a lower page density that matches the fill factor. |
| Unlike index rebuild, compaction doesn't update statistics on the index. | If [automatic statistics update](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>) is insufficient for your workload and you rely on the [index rebuild to update statistics](<../reorganize_and_rebuild_indexes/09_What_to_consider_before_performing.md#a-positive-side-effect-of-index-rebuild>), consider using automatic compaction in combination with a statistics update job. |

For more information about index reorganization and rebuild, see [Optimize index maintenance to improve query performance and reduce resource consumption](<../reorganize_and_rebuild_indexes/_index.md>).
