---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/07_Filtered_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Filtered indexes

[← Permissions](<06_Permissions.md>) · [Limitations →](<08_Limitations.md>) · section 7/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *filtered index* is an optimized, nonclustered index, suited for queries that select a small percentage of rows from a table. It uses a filter predicate to index a portion of the data in the table. A well-designed filtered index can improve query performance, reduce storage costs, and reduce maintenance costs.

### Required SET options for filtered indexes

The `SET` options in the required value column are required whenever any of the following conditions occur:

- You create a filtered index.
- An `INSERT`, `UPDATE`, `DELETE`, or `MERGE` operation modifies the data in a filtered index.
- The query optimizer uses the filtered index to produce the query plan.

| SET options | Required value | Default server value | Default OLE DB and ODBC value | Default DB-Library value |
| --- | --- | --- | --- | --- |
| `ANSI_NULLS` | ON | ON | ON | OFF |
| `ANSI_PADDING` | ON | ON | ON | OFF |
| `ANSI_WARNINGS` <sup>1</sup> | ON | ON | ON | OFF |
| `ARITHABORT` | ON | ON | OFF | OFF |
| `CONCAT_NULL_YIELDS_NULL` | ON | ON | ON | OFF |
| `NUMERIC_ROUNDABORT` | OFF | OFF | OFF | OFF |
| `QUOTED_IDENTIFIER` | ON | ON | ON | OFF |

<sup>1</sup> Setting `ANSI_WARNINGS` to ON implicitly sets `ARITHABORT` to ON when the database compatibility level is set to 90 or higher levels. If the database compatibility level is set to 80 or earlier, you must explicitly set the `ARITHABORT` option to ON.

If the `SET` options are incorrect, the following conditions can occur:

- The filtered index isn't created.

- The Database Engine generates an error, and rolls back INSERT, UPDATE, DELETE, or MERGE statements that change data in the index.

- The query optimizer doesn't consider the index in the execution plan for any Transact-SQL statements.

For more information about filtered indexes, see [Create filtered indexes](<../../../Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/_index.md>).

<a id="LimitRest"></a>

<a id="limitations-and-restrictions"></a>
