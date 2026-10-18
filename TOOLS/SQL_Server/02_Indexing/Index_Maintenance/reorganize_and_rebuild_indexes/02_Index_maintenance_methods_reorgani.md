---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/02_Index_maintenance_methods_reorgani"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Index maintenance methods: reorganize and rebuild

[← Concepts: index fragmentation and page density](<01_Concepts_index_fragmentation_and_p.md>) · [Index maintenance methods: reorganize and rebuild - Reorganize an index →](<03_Index_maintenance_methods_reorgani.md>) · section 2/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can reduce index fragmentation and increase page density by using one of the following methods:

- Reorganize an index
- Rebuild an index

> **Tip**
> For a low overhead alternative to index reorganize and rebuild, see [Automatic index compaction](<../automatic_index_compaction/_index.md>).

For [partitioned](<../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>) indexes, you can use either of the following methods on all partitions or a single partition of an index.
