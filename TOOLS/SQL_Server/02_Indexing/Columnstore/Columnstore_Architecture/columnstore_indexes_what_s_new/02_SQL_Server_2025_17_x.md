---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/02_SQL_Server_2025_17_x"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in columnstore indexes - SQL Server 2025 (17.x)

[← Feature summary for product releases](<01_Feature_summary_for_product_releas.md>) · [SQL Server 2022 (16.x) →](<03_SQL_Server_2022_16_x.md>) · section 2/7 of [What's new in columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - This article explains features by version and the latest new features of SQL Server columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2025 (17.x) added these features:

- Ordered nonclustered columnstore improve query performance in real-time operational analytics.

  For more information, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>).

- An ordered columnstore index (either clustered or nonclustered) can now be created or rebuilt online.

  You can specify `ONLINE = ON` in the [CREATE INDEX](<../../../Index_DDL_Reference/create_index_transact_sql/_index.md>) statement when the `ORDER` clause is present. For more information about online index operations, see [Perform index operations online](<../../../Index_Maintenance/perform_index_operations_online.md>).

- Improved sort quality for ordered clustered columnstore indexes.

  In SQL Server 2025 (17.x), when an ordered clustered columnstore index is built online, the sort algorithm uses `tempdb` instead of sorting the data in memory. If `MAXDOP` for the index build is 1, the build produces a fully ordered clustered columnstore index that doesn't have overlapping segments. This can improve performance of queries using the index. However, index build might take longer because of the additional I/O required for spills to `tempdb`. If a clustered columnstore index already exists, queries can continue using it while the fully ordered online index rebuild is in progress.

  For more information, see [Reduce segment overlap and improve query performance](<../ordered_columnstore_indexes/02_Reduce_segment_overlap_and_improve.md#reduce-segment-overlap-and-improve-query-performance>).

- Improved database and file shrink operations.

  In previous versions of SQL Server, when a clustered columnstore index includes any columns with LOB data types such as **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, the data pages used by these columns can't be moved by the shrink operations. As the result, shrink might be less effective in reclaiming space in the data files.

  In SQL Server 2025 (17.x), both `DBCC SHRINKDATABASE` and `DBCC SHRINKFILE` commands can move data pages used by the LOB columns in columnstore indexes.
