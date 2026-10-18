---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/03_Index_maintenance_methods_reorgani"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Index maintenance methods: reorganize and rebuild - Reorganize an index

[← Index maintenance methods: reorganize and rebuild](<02_Index_maintenance_methods_reorgani.md>) · [Index maintenance methods: reorganize and rebuild - Rebuild an index →](<04_Index_maintenance_methods_reorgani.md>) · section 3/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reorganizing an index is less resource intensive than rebuilding an index. For that reason it should be your preferred index maintenance method, unless there's a specific reason to use index rebuild. Reorganize is always an online operation. This means long-term object-level locks aren't held and queries or updates to the underlying table can continue during the `ALTER INDEX ... REORGANIZE` operation.

- For [rowstore indexes](<../../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>), the Database Engine defragments only the leaf level of clustered and nonclustered indexes on tables and views. It physically reorders the leaf-level pages to match the logical order of the leaf nodes, left to right. Reorganizing also compacts index pages to make page density equal to the [fill factor](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>) of the index. To view the fill factor setting, use [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql). For syntax examples, see [Examples - Rowstore reorganize](<../../Index_DDL_Reference/alter_index_transact_sql/12_Examples_Rowstore_indexes.md#examples-rowstore-indexes>).
- When using [columnstore indexes](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>), the delta store can end up with multiple small row groups after inserting, updating, and deleting data over time. Reorganizing a columnstore index forces delta store row groups into compressed row groups in columnstore, and combines smaller compressed row groups into larger row groups. The reorganize operation also physically removes rows that are marked as deleted in the columnstore. Reorganizing a columnstore index can require additional CPU resources to compress data. While the operation is running, performance can slow. However, once data is compressed, query performance improves. For syntax examples, see [Examples - Columnstore reorganize](<../../Index_DDL_Reference/alter_index_transact_sql/11_Examples_Columnstore_indexes.md#examples-columnstore-indexes>).

<a id="bckmergetsk"></a>

Starting with SQL Server 2019 (15.x), Azure SQL Database, and Azure SQL Managed Instance, the tuple-mover is helped by a background merge task that automatically compresses smaller open delta rowgroups that have existed for some time as determined by an internal threshold, or merges compressed rowgroups from where a large number of rows has been deleted. This improves the columnstore index quality over time. For most cases this dismisses the need for issuing `ALTER INDEX ... REORGANIZE` commands.

> **Tip**
> If you cancel a reorganize operation, or if it's otherwise interrupted, the progress it made to that point is persisted in the database. To reorganize large indexes, the operation can be started and stopped multiple times until it completes.
