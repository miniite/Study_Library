---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/06_Monitor_automatic_index_compaction"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - Monitor automatic index compaction

[← Page density and index fragmentation](<05_Page_density_and_index_fragmentati.md>) · [Frequently asked questions (FAQ) →](<07_Frequently_asked_questions_FAQ.md>) · section 6/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To see the effectiveness of automatic index compaction, you can monitor key index metrics such as the number of pages, the average page density, and the average index fragmentation over time. For more information, see the [Determine key index metrics](#determine-key-index-metrics) example.

You can monitor cumulative compaction statistics for each partition of an index by using the [sys.dm_db_index_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-operational-stats-transact-sql) dynamic management function. These statistics include completed and skipped compaction attempts, moved rows, and deallocated pages. For more information, see the [View compaction statistics for each index partition](#view-compaction-statistics-for-each-index-partition) example.

You can also monitor detailed compaction statistics using [Extended Events](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/_index.md>). For more information, see the [Use an extended event to monitor compaction statistics](#use-an-extended-event-to-monitor-compaction-statistics) example.

## Limitations

The automatic index compaction process considers only the pages in the leaf level of a B-tree index that are contained in an `IN_ROW_DATA` allocation unit. This includes pages in:

- Clustered indexes and constraints.
- Nonclustered indexes and constraints.
- B-tree indexes on the internal tables that store special index types such as XML, full-text, spatial, and columnstore internal rowsets.

The following types of pages aren't eligible for automatic index compaction:

- Pages in heap tables.
- Pages in the `ROW_OVERFLOW_DATA` or `LOB_DATA` allocation units.
- Pages in the compressed rowgroups of columnstore indexes.
- Pages in memory-optimized tables.
