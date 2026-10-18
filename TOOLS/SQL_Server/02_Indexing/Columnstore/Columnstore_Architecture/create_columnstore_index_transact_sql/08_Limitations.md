---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Limitations

[← Filtered indexes](<07_Filtered_indexes.md>) · [Metadata →](<09_Metadata.md>) · section 8/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each column in a columnstore index must be of one of the following common business data types:

- **datetimeoffset** [ ( *n* ) ]
- **datetime2** [ ( *n* ) ]
- **datetime**
- **smalldatetime**
- **date**
- **time** [ ( *n* ) ]
- **float** [ ( *n* ) ]
- **real** [ ( *n* ) ]
- **decimal** [ ( *precision* [ *, scale* ] ) ]
- **numeric** [ ( *precision* [ *, scale* ] ) ]
- **money**
- **smallmoney**
- **bigint**
- **int**
- **smallint**
- **tinyint**
- **bit**
- **nvarchar** [ ( *n* ) ]
- **nvarchar(max)** <sup>1</sup>
- **nchar** [ ( *n* ) ]
- **varchar** [ ( *n* ) ]
- **varchar(max)** <sup>1</sup>
- **char** [ ( *n* ) ]
- **varbinary** [ ( *n* ) ]
- **varbinary(max)** <sup>1</sup>
- **binary** [ ( *n* ) ]
- **uniqueidentifier** <sup>2</sup>

<sup>1</sup> Applies to SQL Server 2017 (14.x), and Azure SQL Database at Premium tier, Standard tier (S3 and above), and all vCore offerings tiers, in clustered columnstore indexes only.

<sup>2</sup> Applies to SQL Server 2014 (12.x) and later versions.

If the underlying table has a column of a data type that isn't supported for columnstore indexes, you must omit that column from the nonclustered columnstore index.

Large object (LOB) data greater than 8 kilobytes is stored in off-row, LOB storage, with just a pointer to the physical location stored within the column segment. The size of the data stored isn't reported in [sys.column_store_segments](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-segments-transact-sql), [sys.column_store_dictionaries](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-dictionaries-transact-sql), or [sys.dm_db_column_store_row_group_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-column-store-row-group-physical-stats-transact-sql).

Columns that use any of the following data types can't be included in a columnstore index:

- **ntext**, **text**, and **image**
- **nvarchar(max)**, **varchar(max)**, and **varbinary(max)** <sup>1</sup>
- **rowversion** (and **timestamp**)
- **sql_variant**
- CLR types (**hierarchyid** and spatial types)
- **xml**
- **uniqueidentifier** <sup>2</sup>

<sup>1</sup> Applies to SQL Server 2016 (13.x) and prior versions, and nonclustered columnstore indexes.

<sup>2</sup> Applies to SQL Server 2012 (11.x).

**Nonclustered columnstore indexes:**

- Can't have more than 1,024 columns.
- Can't be created as a constraint-based index. It's possible to have unique constraints, primary key constraints, and foreign key constraints on a table with a columnstore index. Constraints are always enforced with a row-store index. Constraints can't be enforced with a columnstore (clustered or nonclustered) index.
- Can't include a sparse column.
- Can't be changed by using the `ALTER INDEX` statement. To change the nonclustered index, you must drop and re-create the columnstore index instead. You can use `ALTER INDEX` to disable and rebuild a columnstore index.
- Can't be created by using the `INCLUDE` keyword.
- Can't specify the `ASC` or `DESC` keywords in the list of index columns. Columnstore indexes are ordered according to the compression algorithms.
- In Azure SQL Database, SQL database in Microsoft Fabric, Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup>, and SQL Server 2025 (17.x) can be ordered by including the `ORDER` clause. For more information, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>).
- Can't include LOB columns of type **nvarchar(max)**, **varchar(max)**, and **varbinary(max)** in nonclustered columnstore indexes. Only clustered columnstore indexes support LOB types, beginning in the SQL Server 2017 (14.x) version, Azure SQL Database (configured at Premium tier, Standard tier (S3 and above), and all vCore offerings tiers). Prior versions don't support LOB types in clustered and nonclustered columnstore indexes.
- Starting with SQL Server 2016 (13.x), you can create a nonclustered columnstore index on an indexed view.

**Columnstore indexes can't be combined with the following features:**

- Computed columns. Starting with SQL Server 2017 (14.x), a clustered columnstore index can contain a non-persisted computed column. However, in SQL Server 2017 (14.x), clustered columnstore indexes can't contain persisted computed columns, and you can't create nonclustered indexes on computed columns.
- Page and row compression, and the **vardecimal** storage format. (A columnstore index is already compressed in a different format.)
- Replication with clustered columnstore indexes. Nonclustered columnstore indexes are supported. For more information, see [sp_addarticle](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addarticle-transact-sql).
- Filestream.

You can't use cursors or triggers on a table with a clustered columnstore index. This restriction doesn't apply to nonclustered columnstore indexes. You can use cursors and triggers on a table with a nonclustered columnstore index.

**SQL Server 2014 (12.x) specific limitations:**

The following limitations apply only to SQL Server 2014 (12.x). In this release, you can use updateable, clustered columnstore indexes. Nonclustered columnstore indexes are still read-only.

- Change tracking. You can't use change tracking with columnstore indexes.
- Change data capture. This feature can't be enabled on tables with a clustered columnstore index. Starting with SQL Server 2016 (13.x), change data capture can be enabled on tables with a nonclustered columnstore index.
- Readable secondary. You can't access a clustered columnstore index (CCI) from a readable secondary of an Always On readable availability group. You can access a nonclustered columnstore index (NCCI) from a readable secondary.
- Multiple Active Result Sets (MARS). SQL Server 2014 (12.x) uses this feature for read-only connections to tables with a columnstore index. However, SQL Server 2014 (12.x) doesn't support this feature for concurrent data manipulation language (DML) operations on a table with a columnstore index. If you try to use the feature for this purpose, SQL Server terminates the connections and cancels the transactions.
- Nonclustered columnstore indexes can't be created on a view or indexed view.

For information about the performance benefits and limitations of columnstore indexes, see [Columnstore indexes: overview](<../columnstore_indexes_overview/_index.md>).
