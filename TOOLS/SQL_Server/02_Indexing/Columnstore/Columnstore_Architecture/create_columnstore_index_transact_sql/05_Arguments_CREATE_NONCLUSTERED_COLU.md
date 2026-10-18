---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/05_Arguments_CREATE_NONCLUSTERED_COLU"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Arguments - CREATE [NONCLUSTERED] COLUMNSTORE INDEX

[← Arguments - WITH options](<04_Arguments_WITH_options.md>) · [Permissions →](<06_Permissions.md>) · section 5/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a nonclustered columnstore index on a rowstore table stored as a heap or clustered index. The index can have a filtered condition, and doesn't need to include all of the columns of the underlying table. The columnstore index requires enough space to store a copy of the data. You can update the index, and it's updated as the underlying table is changed. The nonclustered columnstore index on a clustered index enables real-time analytics.

#### *index_name*

Specifies the name of the index. *index_name* must be unique within the table, but doesn't have to be unique within the database. Index names must follow the rules of [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

#### ( *column* [ ,...*n* ] )

Specifies the columns to store. A nonclustered columnstore index is limited to 1,024 columns.

Each column must be of a supported data type for columnstore indexes. See [Limitations and restrictions](#limitations-and-restrictions) for a list of the supported data types.

#### ON [ *database_name*. [ *schema_name* ] . | *schema_name* . ] *table_name*

Specifies the one-, two-, or three-part name of the table that contains the index.

#### ORDER for nonclustered columnstore

The columns specified in the `ORDER` clause for a nonclustered columnstore index must be a subset of the index columns.

Introduces order for segments of the specified columns. Columnstore order aids with [segment elimination](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/03_Segment_elimination.md#segment-elimination>), especially with string data. For more information, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>) and [Columnstore indexes - design guidance](<../columnstore_indexes_design_guidance/_index.md>). Design and performance considerations in these articles generally apply to both clustered and nonclustered columnstore indexes.

Use the `column_store_order_ordinal` column in [sys.index_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-index-columns-transact-sql) to determine which columns in a nonclustered columnstore index have ordered segments. The first column in the `ORDER` clause has `column_store_order_ordinal` set to 1, etc.

Columns using the LOB data types (for example, the `(max)` length data types) can't be specified in the `ORDER` clause.

When creating an ordered nonclustered columnstore index, use the `MAXDOP = 1` option for the highest quality sorting, in exchange for a significantly longer duration of the `CREATE INDEX` statement. To create the index as fast as possible, don't limit `MAXDOP`. The highest quality of compression and sorting could aid queries on the columnstore index.

For ordered columnstore index availability, see [Ordered column index availability](<../columnstore_indexes_overview/04_Ordered_columnstore_indexes.md#ordered-columnstore-index-availability>).

#### WITH options

#### DROP_EXISTING = { OFF | ON }

- DROP_EXISTING = ON

  The existing index is dropped and rebuilt. The index name specified must be the same as a currently existing index; however, the index definition can be modified. For example, you can specify different columns, or index options.

- DROP_EXISTING = OFF

  An error is shown if the specified index name already exists. The index type can't be changed by using DROP_EXISTING. In backward-compatible syntax, WITH DROP_EXISTING is equivalent to WITH DROP_EXISTING = ON.

##### MAXDOP = *max_degree_of_parallelism*

Overrides the [Server configuration: max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option) configuration option during the index operation. Use MAXDOP to limit the number of processors used in a parallel plan execution. The maximum is 64 processors.

*max_degree_of_parallelism* values can be:

- 1, which means to suppress parallel plan generation.
- \>1, which means to restrict the maximum number of processors used in a parallel index operation to the specified number, or fewer, based on the current system workload. For example, when MAXDOP = 4, the number of processors used is 4 or less.
- 0 (default), which means to use the actual number of processors or fewer based on the current system workload.

For more information, see [Configure parallel index operations](<../../../Index_Maintenance/configure_parallel_index_operations.md>).

> **Note**
> Parallel index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

##### ONLINE = [ON | OFF]

- `ON` specifies that the columnstore index remains online and available, while the new copy of the index is being built.
- `OFF` specifies that the index isn't available for use while the new copy is being built. In a nonclustered index, the base table remains available. Only the nonclustered columnstore index isn't used to satisfy queries until the new index is complete.

```sql
CREATE COLUMNSTORE INDEX ncci
    ON Sales.OrderLines(StockItemID, Quantity, UnitPrice, TaxRate) WITH (ONLINE = ON);
```

##### COMPRESSION_DELAY = 0 | *delay* [ MINUTES ]

Specifies a lower bound on how long a row should stay in a delta rowgroup, before it's eligible for migration to a compressed rowgroup. For example, you can say that if a row is unchanged for 120 minutes, that row is eligible for compressing into columnar storage format.

For a columnstore index on disk-based tables, the time when a row was inserted or updated isn't tracked. Instead, the delta rowgroup closed time is used as a proxy for the row. The default duration is 0 minutes. A row is migrated to columnar storage after 1 million rows accumulate in the delta rowgroup, and it's marked closed.

##### DATA_COMPRESSION

Specifies the data compression option for the specified table, partition number, or range of partitions. Applies only to columnstore indexes, including both nonclustered and clustered. The options are as follows:

- `COLUMNSTORE` is the default, and specifies to compress with the most performant columnstore compression. This option is the typical choice.
- `COLUMNSTORE_ARCHIVE` further compresses the table or partition to a smaller size. You can use this option for archival, or for other situations that require a smaller storage size and can afford more time for storage and retrieval.

For more information about compression, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

##### WHERE \<filter_expression> [ AND \<filter_expression> ]

Called a filter predicate, this option specifies which rows to include in the index. SQL Server creates filtered statistics on the data rows in the filtered index.

The filter predicate uses simple comparison logic. Comparisons that use `NULL` literals aren't allowed with the comparison operators. Use the `IS NULL` and `IS NOT NULL` operators instead.

Here are some examples of filter predicates for the `Production.BillOfMaterials` table:

- `WHERE StartDate > '20000101' AND EndDate <= '20000630'`
- `WHERE ComponentID IN (533, 324, 753)`
- `WHERE StartDate IN ('20000404', '20000905') AND EndDate IS NOT NULL`

For guidance on filtered indexes, see [Create filtered indexes](<../../../Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/_index.md>).

#### ON options

The following options specify the filegroups on which the index is created.

##### *partition_scheme_name* ( *column_name* )

Specifies the partition scheme that defines the filegroups onto which the partitions of a partitioned index are mapped. The partition scheme must exist within the database by executing [CREATE PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-scheme-transact-sql).

*column_name* specifies the column against which a partitioned index is partitioned. This column must match the data type, length, and precision of the argument of the partition function that *partition_scheme_name* is using. *column_name* isn't restricted to the columns in the index definition. When partitioning a columnstore index, Database Engine adds the partitioning column as a column of the index, if it isn't already specified.

If the table is partitioned, and *partition_scheme_name* or *filegroup* aren't specified, then the index is placed in the same partition scheme and uses the same partitioning column as the underlying table.

A columnstore index on a partitioned table must be partition aligned. For more information about partitioning indexes, see [Partitioned tables and indexes](<../../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).

##### *filegroup_name*

Specifies a filegroup name on which to create the index. If *filegroup_name* isn't specified and the table isn't partitioned, the index uses the same filegroup as the underlying table. The filegroup must already exist.

##### "default"

Creates the specified index on the default filegroup.

The term default, in this context, isn't a keyword. It's an identifier for the default filegroup and must be delimited, as in `ON "default"` or `ON [default]`. If `"default"` is specified, the QUOTED_IDENTIFIER option must be ON for the current session, which is the default setting. For more information, see [SET QUOTED_IDENTIFIER](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-quoted-identifier-transact-sql).
