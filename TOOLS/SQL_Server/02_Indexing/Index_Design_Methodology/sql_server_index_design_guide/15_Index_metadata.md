---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/15_Index_metadata"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Index metadata

[← Memory-optimized nonclustered index design guidelines](<14_Memory_optimized_nonclustered_inde.md>) · [Related content →](<16_Related_content.md>) · section 15/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To examine index metadata such as index definitions, properties, and data statistics, use the following system views:

- [sys.objects](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-objects-transact-sql)
- [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql)
- [sys.index_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-index-columns-transact-sql)
- [sys.columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-columns-transact-sql)
- [sys.types](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-types-transact-sql)
- [sys.partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-partitions-transact-sql)
- [sys.internal_partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-internal-partitions-transact-sql)
- [sys.dm_db_index_usage_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-index-usage-stats-transact-sql)
- [sys.dm_db_partition_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-partition-stats-transact-sql)
- [sys.dm_db_index_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-index-operational-stats-transact-sql)

The previous views apply to all index types. For columnstore indexes, additionally use the following views:

- [sys.column_store_row_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-row-groups-transact-sql)
- [sys.column_store_segments](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-segments-transact-sql)
- [sys.column_store_dictionaries](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-dictionaries-transact-sql)
- [sys.dm_column_store_object_pool](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-column-store-object-pool-transact-sql)
- [sys.dm_db_column_store_row_group_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-column-store-row-group-operational-stats-transact-sql)
- [sys.dm_db_column_store_row_group_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-column-store-row-group-physical-stats-transact-sql)

For columnstore indexes, all columns are stored in the metadata as included columns. The columnstore index doesn't have key columns.

For indexes on memory-optimized tables, additionally use the following views:

- [sys.hash_indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-hash-indexes-transact-sql)
- [sys.dm_db_xtp_hash_index_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-xtp-hash-index-stats-transact-sql)
- [sys.dm_db_xtp_index_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-xtp-index-stats-transact-sql)
- [sys.dm_db_xtp_nonclustered_index_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-xtp-nonclustered-index-stats-transact-sql)
- [sys.dm_db_xtp_object_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-xtp-object-stats-transact-sql)
- [sys.dm_db_xtp_table_memory_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-xtp-table-memory-stats-transact-sql)
- [sys.memory_optimized_tables_internal_attributes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-memory-optimized-tables-internal-attributes-transact-sql)
