---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql/05_Filtered_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL) - Filtered indexes

[← Partitioned indexes](<04_Partitioned_indexes.md>) · [Index key size →](<06_Index_key_size.md>) · section 5/16 of [CREATE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/16)** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A filtered index is an optimized nonclustered index, suited for queries that select a small percentage of rows from a table. It uses a filter predicate to index a portion of the data in the table. A well-designed filtered index can improve query performance, reduce storage costs, and reduce maintenance costs.

### Required SET options for filtered indexes

The `SET` options in the **Required value** column are required whenever any of the following conditions occur:

- You create a filtered index.
- An `INSERT`, `UPDATE`, `DELETE`, or `MERGE` statement modifies data in a filtered index.
- The filtered index is used by the query optimizer to produce the query plan.

    | `SET` option | Required value | Default server value | Default OLE DB and ODBC value | Default DB-Library value |
    | -- | --- | --- | --- | --- |
    | `ANSI_NULLS` | `ON` | `ON` | `ON` | `OFF` |
    | `ANSI_PADDING` | `ON` | `ON` | `ON` | `OFF` |
    | `ANSI_WARNINGS`<sup>1</sup> | `ON` | `ON` | `ON` | `OFF` |
    | `ARITHABORT` | `ON` | `ON` | `OFF` | `OFF` |
    | `CONCAT_NULL_YIELDS_NULL` | `ON` | `ON` | `ON` | `OFF` |
    | `NUMERIC_ROUNDABORT` | `OFF` | `OFF` | `OFF` | `OFF` |
    | `QUOTED_IDENTIFIER` | `ON` | `ON` | `ON` | `OFF` |

     <sup>1</sup> Setting `ANSI_WARNINGS` to `ON` implicitly sets `ARITHABORT` to `ON` when the database compatibility level is set to 90 or higher. If the database compatibility level is set to 80 or earlier, the `ARITHABORT` option must explicitly be set to `ON`.

If the `SET` options are incorrect, the following conditions can occur:

- Creating the filtered index fails.
- The Database Engine generates an error and rolls back the `INSERT`, `UPDATE`, `DELETE`, or `MERGE` statement that changes data in the index.
- Query optimizer doesn't consider the index in the execution plan for any Transact-SQL statements.

For more information about filtered indexes, see [Create filtered indexes](<../../Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/_index.md>) and the [SQL Server index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

## Spatial indexes

For information about spatial indexes, see [CREATE SPATIAL INDEX](<../../Special_Indexes/create_spatial_index_transact_sql/_index.md>) and [Spatial indexes overview](https://learn.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview).

## XML indexes

For information about XML indexes see, [CREATE XML INDEX](<../../Special_Indexes/create_xml_index_transact_sql/_index.md>) and [XML Indexes (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server).
