---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/03_Arguments_CREATE_CLUSTERED_COLUMNS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Arguments - CREATE CLUSTERED COLUMNSTORE INDEX

[← Version availability](<02_Version_availability.md>) · [Arguments - WITH options →](<04_Arguments_WITH_options.md>) · section 3/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a clustered columnstore index in which all of the data is compressed and stored by column. The index includes all of the columns in the table, and stores the entire table. If the existing table is a heap or clustered index, then it's converted to a clustered columnstore index. If the table is already stored as a clustered columnstore index, then the existing index is dropped and rebuilt.

> **Important**
> In SQL database in Fabric, a clustered columnstore index must be created within the same batch or transaction as the table it belongs to. Adding a clustered columnstore index to a table after it has already been created can result in the following error:
>
> ```output
> Msg 35354, Level 16, State 1, Line 63, The statement failed because a clustered columnstore index cannot be created on a table enabled for Change Feed. Consider disabling Change Feed and then creating the clustered columnstore index.
> ```

#### *index_name*

Specifies the name for the new index.

If the table already has a clustered columnstore index, you can specify the same name as the existing index, or you can use the DROP EXISTING option to specify a new name.

#### ON [ *database_name*. [ *schema_name* ] . | *schema_name* . ] *table_name*

Specifies the one-, two-, or three-part name of the table to be stored as a clustered columnstore index. If the table is a heap or has a clustered index, then the table is converted from a rowstore to a columnstore. If the table is already a columnstore, this statement rebuilds the clustered columnstore index.

#### ORDER for clustered columnstore

Introduces order for segments of the specified columns. Columnstore order aids with [segment elimination](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/03_Segment_elimination.md#segment-elimination>), especially with string data. For more information, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>) and [Columnstore indexes - design guidance](<../columnstore_indexes_design_guidance/_index.md>).

Use the `column_store_order_ordinal` column in [sys.index_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-index-columns-transact-sql) to determine which columns in a clustered columnstore index have ordered segments. The first column in the `ORDER` clause has `column_store_order_ordinal` set to 1, etc.

To convert an existing clustered columnstore index to an ordered index, use the `DROP_EXISTING` option.

Columns using the LOB data types (for example, the `(max)` length data types) can't be specified in the `ORDER` clause.

When creating an ordered clustered columnstore index, use the `MAXDOP = 1` option for the highest quality sorting, in exchange for a significantly longer duration of the `CREATE INDEX` statement. To create the index as fast as possible, don't limit `MAXDOP`. The highest quality of compression and sorting could aid queries on the columnstore index.

For ordered columnstore index availability, see [Columnstore indexes: Overview](<../columnstore_indexes_overview/04_Ordered_columnstore_indexes.md#ordered-columnstore-index-availability>).
