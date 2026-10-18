---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/alter_index_transact_sql/10_Data_compression"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER INDEX (Transact-SQL) - Data compression

[← Spatial index restrictions](<09_Spatial_index_restrictions.md>) · [Examples: Columnstore indexes →](<11_Examples_Columnstore_indexes.md>) · section 10/13 of [ALTER INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - Modifies an existing table or view index (rowstore, columnstore, or XML) by disabling, rebuilding, or reorganizing the index; or by setting options on the index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a more information about data compression, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

The following are the key points to consider in the context of index build operations when data compression is used:

- Compression can allow more rows to be stored on a page, but doesn't change the maximum row size.
- Non-leaf pages of an index are not page compressed but can be row compressed.
- Each nonclustered index has an individual compression setting, and doesn't inherit the compression setting of the underlying table.
- When a clustered index is created on a heap, the clustered index inherits the compression state of the heap unless an alternative compression state is specified.

The following considerations apply rebuilding partitioned indexes:

- You can't change the compression setting of a single partition if the table has nonaligned indexes.
- The `ALTER INDEX <index> ... REBUILD PARTITION ... WITH DATA_COMPRESSION = ...` syntax rebuilds the specified partition of the index with the specified compression option. If the `WITH DATA_COMPRESSION` clause is omitted, the existing compression option is used.
- The `ALTER INDEX <index> ... REBUILD PARTITION = ALL` syntax rebuilds all partitions of the index using the existing compression options.
- The `ALTER INDEX <index> ... REBUILD PARTITION = ALL (WITH ...)` syntax rebuilds all partitions of the index. You can choose different compression for different partitions using the `DATA_COMPRESSION = ... ON PARTITIONS ( ...)` clause.

To evaluate how changing `PAGE` and `ROW` compression affects a table, an index, or a partition, use the [sp_estimate_data_compression_savings](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-estimate-data-compression-savings-transact-sql) stored procedure.

## Statistics

When you rebuild an index, the statistics on the index are updated with full scan for non-partitioned indexes, and with the default sampling ratio for partitioned indexes. No other statistics on the table are updated as a part of index rebuild.

## Permissions

The `ALTER` permission on the table or view is required.

## Version notes

- Azure SQL Database doesn't support filegroups other than `PRIMARY`.
- Azure SQL Database and Azure SQL Managed Instance don't support `FILESTREAM` options.
- Columnstore indexes aren't available before SQL Server 2012 (11.x).
- Resumable index operations are available in SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance.

## Basic syntax example

```sql
ALTER INDEX index1 ON table1 REBUILD;
ALTER INDEX ALL ON table1 REBUILD;
ALTER INDEX ALL ON dbo.table1 REBUILD;
```
