---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/16_Execution_plan_caching_and_reuse_E"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Execution plan components

[← Execution plan caching and reuse - Plan cache stores](<15_Execution_plan_caching_and_reuse_P.md>) · [Execution plan caching and reuse - Reuse plans for identical statements →](<17_Execution_plan_caching_and_reuse_R.md>) · section 16/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Database Engine execution plans have the following main components:

#### Compiled plan (or query plan)

The query plan produced by the compilation process is mostly a re-entrant, read-only data structure used by any number of users. It stores information about:

- Physical operators that implement the operation described by logical operators.

- The order of these operators, which determines the order in which data is accessed, filtered, and aggregated.

- The number of estimated rows flowing through the operators.

  > **Note**
  > The query plan also stores information about the statistics objects used for [Cardinality Estimation](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>).

- What support objects must be created, such as [worktables](#worktables) or workfiles in `tempdb`.

The query plan doesn't store any user context or runtime information. The Database Engine determines the number of worker threads each time it retrieves a plan from the plan cache. A cached parallel plan can also run serially.

#### Execution context

Each user that currently executes the query has a data structure that holds the data specific to their execution, such as parameter values. This data structure is called the *execution context*. The execution context data structures are reused, but their content isn't. If another user executes the same query, the data structures are reinitialized with the context for the new user.

![Diagram of the execution context.](<../../../_media/execution_context_9e385c.png>)
