---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/drop_index_transact_sql/02_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DROP INDEX (Transact-SQL) - Arguments

[← Syntax](<01_Syntax.md>) · [Remarks →](<03_Remarks.md>) · section 2/6 of [DROP INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - DROP INDEX removes one or more relational, spatial, filtered, or XML indexes from the current database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *IF EXISTS*

**Applies to**: SQL Server 2016 (13.x) and later versions.

Conditionally drops the index only if it already exists.

#### *index_name*

The name of the index to be dropped.

#### *database_name*

The name of the database.

#### *schema_name*

The name of the schema to which the table or view belongs.

#### *table_or_view_name*

The name of the table or view associated with the index. Spatial indexes are supported only on tables.

To see the details about all indexes in a database, use the [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) catalog view.

Azure SQL Database supports the three-part name format: `database_name.schema_name.object_name` when `database_name` is the current database, or the database_name is `tempdb` and `object_name` starts with `#` or `##`.

#### <drop_clustered_index_option>

**Applies to**: SQL Server 2008 (10.0.x) and later versions, SQL Database.

Controls clustered index options. These options can't be used with other index types.

#### MAXDOP = *max_degree_of_parallelism*

**Applies to**: SQL Server 2008 (10.0.x) and later versions, SQL Database (Performance Levels P2 and P3 only).

Overrides the `max degree of parallelism` configuration option during the index operation. For more information, see [Configure the max degree of parallelism (server configuration option)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option). Use `MAXDOP` to limit the number of processors used in the index build operation. The maximum is 64 processors.

> **Important**
> `MAXDOP` isn't allowed for spatial indexes or XML indexes.

*max_degree_of_parallelism* can be one of the following values.

| Value | Description |
| --- | --- |
| `1` | Suppresses parallel plan generation |
| `>1` | Restricts the maximum number of processors used in a parallel index build operation to the specified number |
| `0` (default) | Uses the actual number of processors or fewer based on the current system workload |

For more information, see [Configure Parallel Index Operations](<../../Index_Maintenance/configure_parallel_index_operations.md>).

> **Note**
> Parallel index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

#### ONLINE = ON | OFF

**Applies to**: SQL Server 2008 (10.0.x) and later versions, Azure SQL Database.

Specifies whether underlying tables and associated indexes are available for queries and data modification during the index operation. The default is `OFF`.

- `ON`: Long-term table locks aren't held. This allows queries or updates to the underlying table to continue.

- `OFF`: Table locks are applied and the table is unavailable during the index operation.

The `ONLINE` option can only be specified when you drop clustered indexes. For more information, see the [Remarks](#remarks) section.

> **Note**
> Online index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

#### MOVE TO { *partition_scheme_name* ( *column_name* ) | *filegroup_name* | "default" }

**Applies to**: SQL Server 2008 (10.0.x) and later versions. SQL Database supports `"default"` as the filegroup name.

Specifies a location to move the data rows that currently are in the leaf level of the clustered index. The data is moved to the new location in the form of a heap. You can specify either a partition scheme or filegroup as the new location, but the partition scheme or filegroup must already exist. `MOVE TO` isn't valid for indexed views or nonclustered indexes. If a partition scheme or filegroup isn't specified, the resulting table is located in the same partition scheme or filegroup as was defined for the clustered index.

If a clustered index is dropped by using `MOVE TO`, any nonclustered indexes on the base table are rebuilt, but they remain in their original filegroups or partition schemes. If the base table is moved to a different filegroup or partition scheme, the nonclustered indexes aren't moved to coincide with the new location of the base table (heap). Therefore, even if the nonclustered indexes were previously aligned with the clustered index, they might no longer be aligned with the heap. For more information about partitioned index alignment, see [Partitioned tables and indexes](<../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).

#### *partition_scheme_name* ( *column_name* )

**Applies to**: SQL Server 2008 (10.0.x) and later versions, SQL Database.

Specifies a partition scheme as the location for the resulting table. The partition scheme must already be created, by executing either [CREATE PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-scheme-transact-sql) or [ALTER PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-partition-scheme-transact-sql). If no location is specified and the table is partitioned, the table is included in the same partition scheme as the existing clustered index.

The column name in the scheme isn't restricted to the columns in the index definition. Any column in the base table can be specified.

#### *filegroup_name*

**Applies to**: SQL Server 2008 (10.0.x) and later versions.

Specifies a filegroup as the location for the resulting table. If no location is specified and the table isn't partitioned, the resulting table is included in the same filegroup as the clustered index. The filegroup must already exist.

#### [default]

Specifies the default location for the resulting table.

> **Note**
> In this context, `default` isn't a keyword. It's an identifier for the default filegroup and must be delimited, as in `MOVE TO "default"` or `MOVE TO [default]`. If `"default"` is specified, the `QUOTED_IDENTIFIER` option must be set `ON` for the current session. This is the default setting. For more information, see [SET QUOTED_IDENTIFIER](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-quoted-identifier-transact-sql).

#### FILESTREAM_ON { *partition_scheme_name* | *filestream_filegroup_name* | "default" }

**Applies to**: SQL Server 2008 (10.0.x) and later versions.

Specifies a location to move the FILESTREAM table that currently is in the leaf level of the clustered index. The data is moved to the new location in the form of a heap. You can specify either a partition scheme or filegroup as the new location, but the partition scheme or filegroup must already exist. `FILESTREAM ON` isn't valid for indexed views or nonclustered indexes. If a partition scheme isn't specified, the data is located in the same partition scheme as was defined for the clustered index.

#### *partition_scheme_name*

Specifies a partition scheme for the FILESTREAM data. The partition scheme must already be created, by executing either [CREATE PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-scheme-transact-sql) or [ALTER PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-partition-scheme-transact-sql). If no location is specified and the table is partitioned, the table is included in the same partition scheme as the existing clustered index.

If you specify a partition scheme for `MOVE TO`, you must use the same partition scheme for `FILESTREAM ON`.

#### *filestream_filegroup_name*

Specifies a FILESTREAM filegroup for FILESTREAM data. If no location is specified and the table isn't partitioned, the data is included in the default FILESTREAM filegroup.

#### [default]

Specifies the default location for the FILESTREAM data.

> **Note**
> In this context, `default` isn't a keyword. It's an identifier for the default filegroup and must be delimited, as in `MOVE TO "default"` or `MOVE TO [default]`. If `"default"` is specified, the `QUOTED_IDENTIFIER` option must be `ON` for the current session. This is the default setting. For more information, see [SET QUOTED_IDENTIFIER](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-quoted-identifier-transact-sql).
