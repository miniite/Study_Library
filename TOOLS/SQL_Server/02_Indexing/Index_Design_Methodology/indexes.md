---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Indexes

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes)

<!-- explainer:start -->
> **From Microsoft Learn** - Indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

## Available index types

The following table lists the types of indexes available in SQL Server and provides links to additional information.

| Index type | Description | Additional information |
| --- | --- | --- |
| Hash | With a hash index, data is accessed through an in-memory hash table. Hash indexes consume a fixed amount of memory, which is a function of the bucket count. | [Indexes on Memory-Optimized Tables](<../Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>)<br /><br />[Hash Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| memory-optimized Nonclustered | For memory-optimized nonclustered indexes, memory consumption is a function of the row count and the size of the index key columns | [Indexes on Memory-Optimized Tables](<../Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>)<br /><br />[Memory-Optimized Nonclustered Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| Clustered | A clustered index sorts and stores the data rows of the table or view in order based on the clustered index key. The clustered index is implemented as a B-tree index structure that supports fast retrieval of the rows, based on their clustered index key values. | [Clustered and nonclustered indexes](<../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>)<br /><br />[Create a clustered index](<../Clustered_Indexes/create_clustered_indexes.md>)<br /><br />[Clustered Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| Nonclustered | A nonclustered index can be defined on a table or view with a clustered index or on a heap. Each index row in the nonclustered index contains the nonclustered key value and a row locator. This locator points to the data row in the clustered index or heap having the key value. The rows in the index are stored in the order of the index key values, but the data rows aren't guaranteed to be in any particular order unless a clustered index is created on the table. | [Clustered and nonclustered indexes](<../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>)<br /><br />[Create nonclustered indexes](<../Nonclustered_Indexes/create_nonclustered_indexes.md>)<br /><br />[Nonclustered Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| Unique | A unique index ensures that the index key contains no duplicate values and therefore every row in the table or view is in some way unique.<br /><br />Uniqueness can be a property of both clustered and nonclustered indexes. | [Create a unique index](<../Nonclustered_Indexes/create_unique_indexes.md>)<br /><br />[Unique Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| Columnstore | An in-memory columnstore index stores and manages data by using column-based data storage and column-based query processing.<br /><br />Columnstore indexes work well for data warehousing workloads that primarily perform bulk loads and read-only queries. Use the columnstore index to achieve up to **10x query performance** gains over traditional row-oriented storage, and up to **7x data compression** over the uncompressed data size. | [Columnstore indexes: overview](<../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>)<br /><br />[Columnstore Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| Index with included columns | A nonclustered index that is extended to include nonkey columns in addition to the key columns. | [Create indexes with included columns](<../Nonclustered_Indexes/Covering_and_Included_Columns/create_indexes_with_included_columns.md>) |
| Index on computed columns | An index on a column that is derived from the value of one or more other columns, or certain deterministic inputs. | [Indexes on computed columns](<indexes_on_computed_columns.md>) |
| Filtered | An optimized nonclustered index, especially suited to cover queries that select from a well-defined subset of data. It uses a filter predicate to index a portion of rows in the table. A well-designed filtered index can improve query performance, reduce index maintenance costs, and reduce index storage costs compared with full-table indexes. | [Create filtered indexes](<../Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/_index.md>)<br /><br />[Filtered Index Design Guidelines](<sql_server_index_design_guide/_index.md>) |
| Spatial | A spatial index provides the ability to perform certain operations more efficiently on spatial objects (*spatial data*) in a column of the **geometry** data type. The spatial index reduces the number of objects on which relatively costly spatial operations need to be applied. | [Spatial Indexes Overview](https://learn.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview) |
| XML | A shredded, and persisted, representation of the XML binary large objects (BLOBs) in the **xml** data type column. | [XML indexes (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server) |
| Full-text | A special type of token-based functional index that is built and maintained by the Microsoft Full-Text Engine for SQL Server. It provides efficient support for sophisticated word searches in character string data. | [Populate Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes) |

> **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<sql_server_index_design_guide/_index.md>).

## Related content

- [Index architecture and design guide](<sql_server_index_design_guide/_index.md>)
- [SORT_IN_TEMPDB Option For Indexes](<../Index_Maintenance/sort_in_tempdb_option_for_indexes/_index.md>)
- [Disable indexes and constraints](<../Index_Maintenance/disable_indexes_and_constraints.md>)
- [Enable indexes and constraints](<../Index_Maintenance/enable_indexes_and_constraints.md>)
- [Rename Indexes](<../Index_Maintenance/rename_indexes.md>)
- [Set Index Options](<../Index_Maintenance/set_index_options.md>)
- [Disk space requirements for index DDL operations](<../Index_Maintenance/disk_space_requirements_for_index_ddl_operati.md>)
- [Optimize index maintenance to improve query performance and reduce resource consumption](<../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>)
- [Specify fill factor for an index](<../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>)
- [Page and extent architecture guide](<../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>)
- [Clustered and nonclustered indexes](<../Nonclustered_Indexes/clustered_and_nonclustered_indexes_described.md>)
