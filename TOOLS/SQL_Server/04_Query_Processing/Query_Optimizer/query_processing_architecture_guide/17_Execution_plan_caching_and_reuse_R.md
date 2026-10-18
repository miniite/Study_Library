---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/17_Execution_plan_caching_and_reuse_R"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Reuse plans for identical statements

[← Execution plan caching and reuse - Execution plan components](<16_Execution_plan_caching_and_reuse_E.md>) · [Execution plan caching and reuse - Cache multiple plans for the same query →](<18_Execution_plan_caching_and_reuse_C.md>) · section 17/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the Database Engine executes any T-SQL statement, it first looks through the plan cache to verify that an existing execution plan for the same T-SQL statement exists. The T-SQL statement qualifies as existing if it literally matches a previously executed T-SQL statement with a cached plan, character by character. The Database Engine reuses any existing plan it finds, saving the overhead of recompiling the T-SQL statement. If no execution plan exists, the Database Engine generates a new execution plan for the query.

> **Note**
> The plan cache doesn't persist execution plans for some T-SQL statements, such as bulk operation statements running on rowstore or statements containing large string literals. These plans exist only while the query is running.

The Database Engine uses an efficient algorithm to find any existing execution plans for any specific T-SQL statement. In most systems, the minimal resources that this scan uses are less than the resources that are saved by reusing existing plans instead of compiling every T-SQL statement.

The algorithms to match new T-SQL statements to existing, unused execution plans in the plan cache require that all object references be fully qualified. For example, assume that `Person` is the default schema for the user executing the following `SELECT` statements. While this example doesn't require that you fully qualify the `Person` table to execute, it means that the second statement doesn't match an existing plan, but the third statement does match:

```sql
USE AdventureWorks2025;
GO

SELECT *
FROM Person;
GO

SELECT *
FROM Person.Person;
GO

SELECT *
FROM Person.Person;
GO
```

Changing any of the following `SET` options for a given execution affects the ability to reuse plans, because the Database Engine performs [constant folding](#constant-folding-and-expression-evaluation) and these options affect the results of such expressions:

- `ANSI_DEFAULTS`
- `ANSI_NULL_DFLT_OFF`
- `ANSI_NULL_DFLT_ON`
- `ANSI_NULLS`
- `ANSI_PADDING`
- `ANSI_WARNINGS`
- `ARITHABORT`
- `CONCAT_NULL_YIELDS_NULL`
- `DATEFIRST`
- `DATEFORMAT`
- `FORCEPLAN`
- `LANGUAGE`
- `NO_BROWSETABLE`
- `NUMERIC_ROUNDABORT`
- `QUOTED_IDENTIFIER`
