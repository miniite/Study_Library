---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/03_How_it_works"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - How it works

[← Benefits and considerations](<02_Benefits_and_considerations.md>) · [When to use index compaction, reorganization, or rebuild →](<04_When_to_use_index_compaction_reorg.md>) · section 3/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic index compaction is part of the background [persistent version store (PVS)](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts#adr-recovery-components) cleaner process. This process periodically removes obsolete row versions from data pages. If you enable automatic index compaction for the database, the PVS cleaner also compacts indexes.

As the cleaner visits each page with recently inserted, updated, or deleted rows, it checks whether the current page has free space available, excluding the free space reserved by the fill factor. If so, the cleaner moves rows from the next page to the current page as long as they fit into the free space. This process then advances forward and repeats for a small number of consecutive page pairs following the page being cleaned.

If a page becomes empty after its rows are moved, it is deallocated. As a result, the total number of used pages in the database decreases, [page density](<../reorganize_and_rebuild_indexes/01_Concepts_index_fragmentation_and_p.md#concepts-index-fragmentation-and-page-density>) increases, and the consumption of storage space, disk I/O, CPU, and buffer pool memory is reduced.

The following diagram shows a conceptual view of data pages in an index before and after compaction.

![Diagram showing a conceptual view of data pages before and after automatic index compaction.](<../../../_media/automatic_index_compaction_before_after_9468e0.svg>)

The compaction process continues in the background as data is modified and obsolete row versions are cleaned up.

The compaction process might skip some pages because of concurrent activity, such as:

- An active transaction using the page.
- An index build or reorganization in progress.
- A shrink operation in progress.
- A large PVS size or a large number of aborted transactions to clean up from PVS.
  - PVS cleanup is prioritized over automatic compaction. Compaction is suspended if PVS size is 150 GB or greater, or if the number of aborted transactions is 1,000 or greater.

For less common reasons why the compaction process might skip pages, see [Use an extended event to monitor compaction statistics](#use-an-extended-event-to-monitor-compaction-statistics).

If a page is skipped, it's considered for compaction the next time it's processed by the PVS cleaner.

Automatic index compaction isn't available for system tables and for system databases other than `msdb`. Indexes with [disabled page locks](<../../Index_DDL_Reference/alter_index_transact_sql/07_Set_options.md#row-and-page-locks-options>) aren't eligible for automatic compaction.

For more information about data pages, see [Page and extent architecture guide](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>).

For more information about indexes, see [Index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).
