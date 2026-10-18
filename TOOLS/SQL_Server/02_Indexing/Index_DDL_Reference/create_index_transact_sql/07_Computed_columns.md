---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql/07_Computed_columns"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL) - Computed columns

[← Index key size](<06_Index_key_size.md>) · [DROP_EXISTING clause →](<08_DROP_EXISTING_clause.md>) · section 7/16 of [CREATE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Indexes can be created on computed columns. In addition, computed columns can have the property `PERSISTED`. This means that the Database Engine stores the computed values in the table, and updates them when any other columns on which the computed column depends are updated. The Database Engine uses these persisted values when it creates an index on the column, and when the index is referenced in a query.

To index a computed column, the computed column must be deterministic and precise. However, using the `PERSISTED` property expands the type of indexable computed columns to include:

- Computed columns based on Transact-SQL and CLR functions and CLR user-defined type methods that are marked deterministic by the user.
- Computed columns based on expressions that are deterministic as defined by the Database Engine but imprecise.

Persisted computed columns require the following `SET` options to be set as shown in the previous section [Required SET options for filtered indexes](#required-set-options-for-filtered-indexes).

The `UNIQUE` or `PRIMARY KEY` constraint can contain a computed column as long as it satisfies all conditions for indexing. Specifically, the computed column must be deterministic and precise or deterministic and persisted. For more information about determinism, see [Deterministic and Nondeterministic Functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/deterministic-and-nondeterministic-functions).

Computed columns derived from **image**, **ntext**, **text**, **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, and **xml** data types can be indexed either as a key or included non-key column as long as the computed column data type is allowable as an index key column or non-key column. For example, you can't create a primary XML index on a computed **xml** column. If the index key size exceeds 900 bytes, a warning message is displayed.

Creating an index on a computed column might cause the failure of an insert or update operation that previously worked. Such a failure might occur when the computed column results in an arithmetic error.

For example, in the following table, although the expression of the computed column `c` appears to result in an arithmetic error when the row is inserted, the `INSERT` statement works.

```sql
CREATE TABLE t1 (a INT, b INT, c AS a/b);
INSERT INTO t1 VALUES (1, 0);
```

However, if you create an index on computed column `c`, the same `INSERT` statement fails.

```sql
CREATE TABLE t1 (a INT, b INT, c AS a/b);
CREATE UNIQUE CLUSTERED INDEX Idx1 ON t1(c);
INSERT INTO t1 VALUES (1, 0);
```

For more information, see [Indexes on computed columns](<../../Index_Design_Methodology/indexes_on_computed_columns.md>).

## Included columns in indexes

Non-key columns, called included columns, can be added to the leaf level of a nonclustered index to improve query performance by covering the query. That is, all columns referenced in the query are included in the index as either key or non-key columns. This allows the query optimizer to obtain all required information from a nonclustered index scan or seek; the table or clustered index data isn't accessed. For more information, see [Create indexes with included columns](<../../Nonclustered_Indexes/Covering_and_Included_Columns/create_indexes_with_included_columns.md>) and the [SQL Server index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

## Specifying index options

SQL Server 2005 (9.x) introduced new index options and also modified the way in which options are specified. In the backward compatible syntax, `WITH option_name` is equivalent to `WITH (option_name = ON)`. When you set index options, the following rules apply:

- New index options can only be specified by using `WITH (<option_name> = <ON | OFF>)`.
- Options can't be specified by using both the backward compatible and new syntax in the same statement. For example, specifying `WITH (DROP_EXISTING, ONLINE = ON)` causes the statement to fail.
- When you create an XML index, the options must be specified by using `WITH (<option_name> = <ON | OFF>)`.
