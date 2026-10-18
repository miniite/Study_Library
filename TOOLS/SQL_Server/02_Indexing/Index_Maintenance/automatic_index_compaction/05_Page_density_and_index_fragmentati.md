---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/05_Page_density_and_index_fragmentati"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - Page density and index fragmentation

[← When to use index compaction, reorganization, or rebuild](<04_When_to_use_index_compaction_reorg.md>) · [Monitor automatic index compaction →](<06_Monitor_automatic_index_compaction.md>) · section 5/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Page density](<../reorganize_and_rebuild_indexes/01_Concepts_index_fragmentation_and_p.md#concepts-index-fragmentation-and-page-density>) and [index fragmentation](<../reorganize_and_rebuild_indexes/01_Concepts_index_fragmentation_and_p.md#concepts-index-fragmentation-and-page-density>) are the two metrics that reflect space consumption by the index and can affect query performance. The [sys.dm_db_index_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-physical-stats-transact-sql) dynamic management function (DMF) reports these metrics in the `avg_page_space_used_in_percent` and `avg_fragmentation_in_percent` columns respectively.

Compaction increases page density by storing more rows on the same page, which improves performance and reduces resource consumption.

You might observe that index fragmentation is higher when you enable automatic index compaction. If this condition occurs, consider:

| Considerations | Recommendations |
| --- | --- |
| In some write-intensive workloads, pages might split again soon after compaction. Page splits increase index fragmentation. | If workload performance is affected as a result, use a one-time index rebuild with a slightly reduced [fill factor](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>) to reduce page splits after compaction.<br /><br />For example, set the fill factor in the 70-95 percent range. However, don't reduce the fill factor unnecessarily or set it too low. Most workloads achieve optimal performance and resource utilization with the fill factor set to the default 100 percent. |
| Deallocating an empty page during compaction can create a gap in the page numbering sequence within an [extent](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/02_Extents.md#extents>). Gaps within extents increase index fragmentation, potentially reducing the size of [read-ahead](<../../../01_Architecture_and_Storage/Pages_and_Extents/reading_pages.md#read-ahead>) I/O. | Even for workloads that benefit from read-ahead, the performance impact of higher fragmentation is minimized because queries read fewer pages after compaction. |

> **Tip**
> For most workloads, the benefits of higher page density outweigh any performance impact from higher index fragmentation.
