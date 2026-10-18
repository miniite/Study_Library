---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/06_Related_tasks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes: overview - Related tasks

[← Metadata](<05_Metadata.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Columnstore indexes: overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - An overview on columnstore indexes. Columnstore indexes are the standard for storing and querying large data warehousing fact tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Task | Reference articles | Notes |
| --- | --- | --- |
| Create a table as a columnstore. | [CREATE TABLE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql) | By default, when you create a table, it uses rowstore as the underlying data format. Beginning with SQL Server 2016 (13.x), you can create the table with a clustered columnstore index by specifying the `INDEX ... CLUSTERED COLUMNSTORE` option. You don't have to first create a rowstore table and then convert it to columnstore. |
| Convert a rowstore table to a columnstore. | [CREATE COLUMNSTORE INDEX (Transact-SQL)](<../create_columnstore_index_transact_sql/_index.md>) | Convert an existing heap or B-tree to a columnstore. Examples show how to handle existing indexes and also the name of the index when performing this conversion. |
| Create a nonclustered columnstore index on a rowstore table. | [CREATE COLUMNSTORE INDEX (Transact-SQL)](<../create_columnstore_index_transact_sql/_index.md>) | A rowstore table can have one nonclustered columnstore index. Beginning with SQL Server 2016 (13.x), the nonclustered columnstore index can have a filtered condition. Examples show the basic syntax. |
| Convert a columnstore table to a rowstore. | [CREATE CLUSTERED INDEX (Transact-SQL)](<../create_columnstore_index_transact_sql/12_Examples_Azure_Synapse_Analytics.md#d-convert-a-columnstore-table-to-a-rowstore-table-with-a-clustered-index>) or [Convert a columnstore table back to a rowstore heap](<../create_columnstore_index_transact_sql/12_Examples_Azure_Synapse_Analytics.md#e-convert-a-columnstore-table-back-to-a-rowstore-heap>) | Usually this conversion isn't necessary, but there can be times when you need to convert. Examples show how to convert a columnstore to a heap or clustered index. |
| Create columnstore indexes for data warehousing. | [Columnstore indexes for data warehousing](<../columnstore_indexes_data_warehouse.md>) | Describes how to use columnstore indexes for fast data warehousing queries. |
| Create indexes for operational analytics. | [Get started with columnstore for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>) | Describes how to create complementary columnstore and B-tree indexes, so that OLTP queries use B-tree indexes and analytics queries use columnstore indexes. |
| Use a B-tree index to enforce a primary key constraint on a columnstore index. | [Columnstore indexes for data warehousing](<../columnstore_indexes_data_warehouse.md>) | Shows how to combine B-tree and columnstore indexes to enforce the primary key constraint on a columnstore table. |
| Create a memory-optimized table with a columnstore index. | [CREATE TABLE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql) | Beginning with SQL Server 2016 (13.x), you can create a memory-optimized table with a columnstore index. The columnstore index can also be added after the table is created by using the `ALTER TABLE ADD INDEX` syntax. |
| Load data into a columnstore index. | [Columnstore indexes data loading](<../../Loading_Updates_and_Maintenance/columnstore_indexes_data_loading_guidance/_index.md>) |  |
| Drop a columnstore index. | [DROP INDEX (Transact-SQL)](<../../../Index_DDL_Reference/drop_index_transact_sql/_index.md>) | Dropping a columnstore index uses the standard `DROP INDEX` syntax that B-tree indexes use. Dropping a clustered columnstore index converts the columnstore table to a heap. |
| Delete a row from a columnstore index. | [DELETE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/delete-transact-sql) | Use [DELETE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/delete-transact-sql) to delete a row.<br /><br />**columnstore row**: the Database Engine marks the row as logically deleted, but doesn't reclaim the physical storage for the row until the index is rebuilt.<br />**deltastore row**: the Database Engine logically and physically deletes the row. |
| Update a row in the columnstore index. | [UPDATE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql) | Use [UPDATE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/update-transact-sql) to update a row.<br /><br />**columnstore row**: the Database Engine marks the row as logically deleted and then inserts the updated row into the deltastore.<br />**deltastore row**: the Database Engine updates the row in the deltastore. |
| Maintain a columnstore index. | [ALTER INDEX ... REBUILD](<../../../Index_DDL_Reference/alter_index_transact_sql/_index.md>)<br /><br />[REORGANIZE a columnstore index](<../../../Index_DDL_Reference/alter_index_transact_sql/02_Arguments.md#reorganize-a-columnstore-index>)<br /><br />[Index maintenance methods: reorganize and rebuild](<../../../Index_Maintenance/reorganize_and_rebuild_indexes/02_Index_maintenance_methods_reorgani.md#index-maintenance-methods-reorganize-and-rebuild>) | In most cases, `ALTER INDEX ... REORGANIZE` provides results similar to `ALTER INDEX ... REBUILD` but with lower resource consumption. `ALTER INDEX ... REORGANIZE` always runs online. Both options defragment a columnstore index and force rows in the deltastore to go into the columnstore.<br /><br />Starting with SQL Server 2019 (15.x), in Azure SQL Database, and in Azure SQL Managed Instance, columnstore index quality is maintained automatically, removing the need for periodic index maintenance in most cases. |
