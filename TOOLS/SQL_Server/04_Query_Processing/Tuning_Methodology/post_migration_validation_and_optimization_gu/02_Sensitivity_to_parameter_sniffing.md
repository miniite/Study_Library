---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/post_migration_validation_and_optimization_gu/02_Sensitivity_to_parameter_sniffing"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Post-migration validation and optimization guide - Sensitivity to parameter sniffing

[← Common performance scenarios + Query regressions due to change in cardinality estimator (CE) version](<01_Common_performance_scenarios_Query.md>) · [Missing indexes →](<03_Missing_indexes.md>) · section 2/6 of [Post-migration validation and optimization guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about the post-migration validation and optimization steps in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** Foreign platform (such as Oracle, DB2, MySQL, and Sybase) to SQL Server migration.

> **Note**
> For SQL Server to SQL Server migrations, if this issue existed in the source SQL Server, migrating to a newer version of SQL Server as-is doesn't address this scenario.

SQL Server compiles query plans on stored procedures by using sniffing the input parameters at the first compile, generating a parameterized and reusable plan, optimized for that input data distribution. Even if not stored procedures, most statements generating trivial plans are parameterized. After a plan is first cached, any future execution maps to a previously cached plan.

A potential problem arises when that first compilation doesn't use the most common sets of parameters for the usual workload. For different parameters, the same execution plan becomes inefficient. For more information on this article, see [Parameter sensitivity](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

### Steps to resolve

1. Use the `RECOMPILE` hint. A plan is calculated every time adapted to each parameter value.

1. Rewrite the stored procedure to use the option `(OPTIMIZE FOR(<input parameter> = <value>))`. Decide which value to use that suits most of the relevant workload, creating and maintaining one plan that becomes efficient for the parameterized value.

1. Rewrite the stored procedure using local variable inside the procedure. Now the optimizer uses the density vector for estimations, resulting in the same plan regardless of the parameter value.

1. Rewrite the stored procedure to use the option `(OPTIMIZE FOR UNKNOWN)`. Same effect as using the local variable technique.

1. Rewrite the query to use the hint `DISABLE_PARAMETER_SNIFFING`. Same effect as using the local variable technique by totally disabling parameter sniffing, unless `OPTION(RECOMPILE)`, `WITH RECOMPILE` or `OPTIMIZE FOR <value>` is used.

> **Tip**
> Use the Management Studio Plan Analysis feature to quickly identify if this is an issue. For more information, see [New in SSMS: Query Performance Troubleshooting made easier](https://learn.microsoft.com/en-us/archive/blogs/sql_server_team/new-in-ssms-query-performance-troubleshooting-made-easier).

<a id="MissingIndexes"></a>
