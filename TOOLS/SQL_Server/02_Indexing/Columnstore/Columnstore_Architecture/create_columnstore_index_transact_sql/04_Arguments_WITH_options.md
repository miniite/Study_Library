---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/04_Arguments_WITH_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Arguments - WITH options

[← Arguments - CREATE CLUSTERED COLUMNSTORE INDEX](<03_Arguments_CREATE_CLUSTERED_COLUMNS.md>) · [Arguments - CREATE [NONCLUSTERED] COLUMNSTORE INDEX →](<05_Arguments_CREATE_NONCLUSTERED_COLU.md>) · section 4/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

##### DROP_EXISTING = [OFF] | ON

`DROP_EXISTING = ON` specifies to drop the existing index, and create a new columnstore index.

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines WITH (DROP_EXISTING = ON);
```

The default, DROP_EXISTING = OFF, expects the index name is the same as the existing name. An error occurs if the specified index name already exists.

##### MAXDOP = *max_degree_of_parallelism*

This option can override the existing maximum degree of parallelism server configuration during the index operation. Use MAXDOP to limit the number of processors used in a parallel plan execution. The maximum is 64 processors.

*max_degree_of_parallelism* values can be:

- 1, which means to suppress parallel plan generation.
- \>1, which means to restrict the maximum number of processors used in a parallel index operation to the specified number, or fewer, based on the current system workload. For example, when MAXDOP = 4, the number of processors used is 4 or less.
- 0 (default), which means to use the actual number of processors, or fewer, based on the current system workload.

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines WITH (MAXDOP = 2);
```

For more information, see [Server configuration: max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option), and [Configure parallel index operations](<../../../Index_Maintenance/configure_parallel_index_operations.md>).

###### COMPRESSION_DELAY = 0 | *delay* [ MINUTES ]

For a disk-based table, *delay* specifies the minimum number of minutes that a delta rowgroup in the closed state must remain in the delta rowgroup. SQL Server can then compress it into the compressed rowgroup. Because disk-based tables don't track insert and update times on individual rows, SQL Server applies the delay to delta rowgroups in the closed state.

The default is 0 minutes.

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines WITH (COMPRESSION_DELAY = 10 MINUTES);
```

For recommendations on when to use COMPRESSION_DELAY, see [Get started with columnstore indexes for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>).

##### DATA_COMPRESSION = COLUMNSTORE | COLUMNSTORE_ARCHIVE

Specifies the data compression option for the specified table, partition number, or range of partitions. The options are as follows:

- `COLUMNSTORE` is the default, and specifies to compress with the most performant columnstore compression. This option is the typical choice.
- `COLUMNSTORE_ARCHIVE` further compresses the table or partition to a smaller size. Use this option for situations such as archival, which requires a smaller storage size and can afford more time for storage and retrieval.

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines WITH (DATA_COMPRESSION = COLUMNSTORE_ARCHIVE);
```

For more information about compression, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

###### ONLINE = [ON | OFF]

- `ON` specifies that the columnstore index remains online and available, while the new copy of the index is being built.
- `OFF` specifies that the index isn't available for use while the new copy is being built.

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines WITH (ONLINE = ON);
```

#### ON options

With these options, you can specify options for data storage, such as a partition scheme, a specific filegroup, or the default filegroup. If the ON option isn't specified, the index uses the settings partition or filegroup settings of the existing table.

*partition_scheme_name* ( *column_name* ) specifies the partition scheme for the table. The partition scheme must already exist in the database. To create the partition scheme, see [CREATE PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-scheme-transact-sql).

*column_name* specifies the column against which a partitioned index is partitioned. This column must match the data type, length, and precision of the argument of the partition function that *partition_scheme_name* is using.

*filegroup_name* specifies the filegroup for storing the clustered columnstore index. If no location is specified and the table isn't partitioned, the index uses the same filegroup as the underlying table or view. The filegroup must already exist.

To create the index on the default filegroup, use `"default"` or `[default]`. If you specify `"default"`, the `QUOTED_IDENTIFIER` option must be `ON` for the current session. `QUOTED_IDENTIFIER` is `ON` by default. For more information, see [SET QUOTED_IDENTIFIER](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-quoted-identifier-transact-sql).
