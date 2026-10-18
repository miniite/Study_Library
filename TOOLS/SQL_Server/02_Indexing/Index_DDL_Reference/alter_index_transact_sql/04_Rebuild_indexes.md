---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/alter_index_transact_sql/04_Rebuild_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER INDEX (Transact-SQL) - Rebuild indexes

[← Remarks](<03_Remarks.md>) · [Reorganize indexes →](<05_Reorganize_indexes.md>) · section 4/13 of [ALTER INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Modifies an existing table or view index (rowstore, columnstore, or XML) by disabling, rebuilding, or reorganizing the index; or by setting options on the index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rebuilding an index drops and re-creates the index. This removes fragmentation, reclaims disk space by compacting the pages based on the specified or existing fill factor setting, and reorders the index rows in contiguous pages. When `ALL` is specified, all indexes on the table are dropped and rebuilt in a single transaction. Foreign key constraints don't have to be dropped in advance. When indexes with 128 extents or more are rebuilt, the Database Engine defers the actual page deallocations, and their associated locks, until after the transaction commits. For more information, see [Deferred deallocation](<../drop_index_transact_sql/03_Remarks.md#deferred-deallocation>).

For more information, see [Optimize index maintenance to improve query performance and reduce resource consumption](<../../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>).

<a id="reorganizing-indexes"></a>
