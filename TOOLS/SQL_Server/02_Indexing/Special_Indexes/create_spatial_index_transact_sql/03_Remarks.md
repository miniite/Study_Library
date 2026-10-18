---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_spatial_index_transact_sql/03_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-spatial-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE SPATIAL INDEX (Transact-SQL) - Remarks

[← Arguments](<02_Arguments.md>) · [Examples →](<04_Examples.md>) · section 3/5 of [CREATE SPATIAL INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - CREATE SPATIAL INDEX (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-spatial-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-spatial-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every option can be specified only once per CREATE SPATIAL INDEX statement. Specifying a duplicate of any option raises an error.  
  
You can create up to 249 spatial indexes on each spatial column in a table. Creating more than one spatial index on specific spatial column can be useful, for example, to index different tessellation parameters in a single column.  
  
> **Important**
> There are a number of other restrictions on creating a spatial index. For more information, see [Spatial Indexes Overview](https://learn.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview).  
  
An index build cannot make use of available process parallelism.

## Methods supported on spatial indexes

Under certain conditions, spatial indexes support a number of set-oriented geometry methods. For more information, see [Spatial Indexes Overview](https://learn.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview).

## Spatial indexes and partitioning

By default, if a spatial index is created on a partitioned table, the index is partitioned according to the partition scheme of the table. This assures that index data and the related row are stored in the same partition.  
  
In this case, to alter the partition scheme of the base table, you would have to drop the spatial index before you can repartition the base table. To avoid this restriction, when you are creating a spatial index, you can specify the "ON filegroup" option. For more information, see "Spatial Indexes and Filegroups," later in this topic.

## Spatial indexes and filegroups

By default, spatial indexes are partitioned to the same filegroups as the table on which the index is specified. This can be overridden by using the filegroup specification:  
  
[ ON { *filegroup_name* | "default" } ]     
If you specify a filegroup for a spatial index, the index is placed on that filegroup, regardless of the partitioning scheme of the table.

## Catalog views for spatial indexes

The following catalog views are specific to spatial indexes:  
  
 [sys.spatial_indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-spatial-indexes-transact-sql)  
 Represents the main index information of the spatial indexes.  
  
 [sys.spatial_index_tessellations](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-spatial-index-tessellations-transact-sql)  
 Represents the information about the tessellation scheme and parameters of each of the spatial indexes.

## Additional remarks about creating indexes

For more information about creating indexes, see the "Remarks" section in [CREATE INDEX &#40;Transact-SQL&#41;](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>).

## Permissions

The user must have `ALTER` permission on the table or view, or be a member of the sysadmin fixed server role or the `db_ddladmin` and `db_owner` fixed database roles.
