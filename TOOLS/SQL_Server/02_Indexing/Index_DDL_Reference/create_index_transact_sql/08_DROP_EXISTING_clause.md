---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql/08_DROP_EXISTING_clause"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL) - DROP_EXISTING clause

[← Computed columns](<07_Computed_columns.md>) · [ONLINE option →](<09_ONLINE_option.md>) · section 8/16 of [CREATE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/16)** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the `DROP_EXISTING` clause to rebuild the index, add or drop columns, modify options, modify column sort order, or change the partition scheme or filegroup.

If the index enforces a `PRIMARY KEY` or `UNIQUE` constraint and the index definition isn't altered in any way, the index is dropped and re-created preserving the existing constraint. However, if the index definition is altered the statement fails. To change the definition of a `PRIMARY KEY` or `UNIQUE` constraint, drop the constraint and add a constraint with the new definition.

`DROP_EXISTING` enhances performance when you re-create a clustered index, with either the same or different set of keys, on a table that also has nonclustered indexes. `DROP_EXISTING` replaces the execution of a `DROP INDEX` statement on the old clustered index followed by the execution of a `CREATE INDEX` statement for the new clustered index. The nonclustered indexes are rebuilt once, and then only if the index definition has changed. The `DROP_EXISTING` clause doesn't rebuild the nonclustered indexes when the index definition has the same index name, key and partition columns, uniqueness attribute, and sort order as the original index.

Whether the nonclustered indexes are rebuilt or not, they always remain in their original filegroups or partition schemes and use the original partition functions. If a clustered index is rebuilt to a different filegroup or partition scheme, the nonclustered indexes are not moved to coincide with the new location of the clustered index. Therefore, even if the nonclustered indexes previously aligned with the clustered index, they might no longer be aligned with it. For more information about partitioned index alignment, see [Partitioned tables and indexes](<../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).

The `DROP_EXISTING` clause doesn't sort the data again if the same index key columns are used in the same order and with the same ascending or descending order, unless the index statement specifies a nonclustered index and the `ONLINE` option is set to `OFF`. If the clustered index is disabled, the `CREATE INDEX WITH DROP_EXISTING` operation must be performed with `ONLINE` set to `OFF`. If a nonclustered index is disabled and isn't associated with a disabled clustered index, the `CREATE INDEX WITH DROP_EXISTING` operation can be performed with `ONLINE` set to `OFF` or `ON`.

> **Note**
> When indexes with 128 extents or more are dropped or rebuilt, the Database Engine defers the actual page deallocations, and their associated locks, until after the transaction commits. For more information, see [Deferred deallocation](<../drop_index_transact_sql/03_Remarks.md#deferred-deallocation>).
