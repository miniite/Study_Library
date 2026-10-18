---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/drop_index_transact_sql/04_Use_options_with_DROP_INDEX"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DROP INDEX (Transact-SQL) - Use options with DROP INDEX

[← Remarks](<03_Remarks.md>) · [Examples →](<05_Examples.md>) · section 4/6 of [DROP INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - DROP INDEX removes one or more relational, spatial, filtered, or XML indexes from the current database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set the following index options when you drop a clustered index: `MAXDOP`, `ONLINE`, and `MOVE TO`.

Use `MOVE TO` to drop the clustered index and move the resulting table to another filegroup or partition scheme in a single transaction.

When you specify `ONLINE = ON`, queries and modifications to the underlying data and associated nonclustered indexes aren't blocked by the `DROP INDEX` transaction. Only one clustered index can be dropped online at a time. For a complete description of the `ONLINE` option, see [CREATE INDEX](<../create_index_transact_sql/_index.md>).

You can't drop a clustered index online if the index is disabled on a view, or contains **text**, **ntext**, **image**, **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, or **xml** columns in the leaf-level data rows.

Using the `ONLINE = ON` and `MOVE TO` options requires more temporary disk space.

After an index is dropped, the resulting heap appears in the `sys.indexes` catalog view with `NULL` in the `name` column. To view the table name, join `sys.indexes` with `sys.tables` on `object_id`. For an example query, see example D.

On multiprocessor computers that are running SQL Server 2005 Enterprise edition or later, `DROP INDEX` might use more processors to perform the scan and sort operations associated with dropping the clustered index, just like other queries do. You can manually configure the number of processors that are used to run the `DROP INDEX` statement by specifying the `MAXDOP` index option. For more information, see [Configure Parallel Index Operations](<../../Index_Maintenance/configure_parallel_index_operations.md>).

When a clustered index is dropped, the corresponding heap partitions retain their data compression setting unless the partitioning scheme is modified. If the partitioning scheme is changed, all partitions are rebuilt to an uncompressed state (`DATA_COMPRESSION = NONE`). To drop a clustered index and change the partitioning scheme requires the following two steps:

1. Drop the clustered index.

1. Modify the table by using an `ALTER TABLE ... REBUILD ...` option specifying the compression option.

When a clustered index is dropped `OFFLINE`, only the upper levels of clustered indexes are removed; therefore, the operation is fast. When a clustered index is dropped `ONLINE`, SQL Server rebuilds the heap two times, once for step 1 and once for step 2. For more information about data compression, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

## XML indexes

Options can't be specified when you drop an XML index. Also, you can't use the `<table_or_view_name>.<index_name>` syntax. When a primary XML index is dropped, all associated secondary XML indexes are automatically dropped. For more information, see [XML indexes (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server).

## Spatial indexes

Spatial indexes are supported only on tables. When you drop a spatial index, you can't specify any options or use the `<table_or_view_name>..<index_name>` syntax. The correct syntax is as follows:

```sql
DROP INDEX <spatial_index_name> ON <spatial_table_name>;
```

For more information about spatial indexes, see [Spatial Indexes Overview](https://learn.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview).

## Permissions

To execute `DROP INDEX`, at a minimum, `ALTER` permission on the table or view is required. This permission is granted by default to the `sysadmin` fixed server role and the `db_ddladmin` and `db_owner` fixed database roles.
