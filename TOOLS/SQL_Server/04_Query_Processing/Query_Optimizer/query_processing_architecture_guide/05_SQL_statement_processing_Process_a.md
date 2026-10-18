---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/05_SQL_statement_processing_Process_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - Process a SELECT statement

[← SQL statement processing - Optimize SELECT statements](<04_SQL_statement_processing_Optimize.md>) · [SQL statement processing - Constant folding and expression evaluation →](<06_SQL_statement_processing_Constant.md>) · section 5/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine processes a single `SELECT` statement by following these steps:

1. The parser scans the `SELECT` statement and breaks it into logical units such as keywords, expressions, operators, and identifiers.
1. A *query tree*, sometimes referred to as a *sequence tree*, is built describing the logical steps needed to transform the source data into the format required by the result set.
1. The Query Optimizer analyzes different ways to access the source tables. It selects the series of steps that returns the results fastest while using fewer resources. It updates the query tree to record this exact series of steps. The final, optimized version of the query tree is called the execution plan.
1. The relational engine starts executing the plan. As it processes steps that need data from the base tables, it requests the required rowsets from the storage engine.
1. The relational engine processes the data returned from the storage engine into the format defined for the result set and returns the result set to the client.
