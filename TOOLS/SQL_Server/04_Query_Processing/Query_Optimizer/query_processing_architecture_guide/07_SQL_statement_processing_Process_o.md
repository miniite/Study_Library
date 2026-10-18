---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/07_SQL_statement_processing_Process_o"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - Process other statements

[← SQL statement processing - Constant folding and expression evaluation](<06_SQL_statement_processing_Constant.md>) · [SQL statement processing - Worktables →](<08_SQL_statement_processing_Worktable.md>) · section 7/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The basic steps for processing a `SELECT` statement apply to other T-SQL statements such as `INSERT`, `UPDATE`, and `DELETE`. Both `UPDATE` and `DELETE` statements must target the set of rows to modify or delete. The process of identifying these rows is the same process used to identify the source rows that contribute to the result set of a `SELECT` statement. Both `UPDATE` and `INSERT` statements might contain embedded `SELECT` statements that provide the data values to update or insert.

Even Data Definition Language (DDL) statements, such as `CREATE PROCEDURE` or `ALTER TABLE`, resolve to a series of relational operations on the system catalog tables and sometimes (such as `ALTER TABLE ADD COLUMN`) against the data tables.
