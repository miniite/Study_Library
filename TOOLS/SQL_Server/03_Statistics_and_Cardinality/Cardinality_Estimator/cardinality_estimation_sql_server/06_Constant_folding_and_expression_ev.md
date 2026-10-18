---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/06_Constant_folding_and_expression_ev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - Constant folding and expression evaluation during Cardinality Estimation

[← How to activate the best query plan](<05_How_to_activate_the_best_query_pla.md>) · [Examples of CE improvements →](<07_Examples_of_CE_improvements.md>) · section 6/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine evaluates some constant expressions early to improve query performance. This is referred to as constant folding. A constant is a Transact-SQL literal, such as `3`, `'ABC'`, `'2005-12-31'`, `1.0e3`, or `0x12345678`. For more information, see [Constant Folding](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>).

In addition, some expressions that aren't constant folded but whose arguments are known at compile time, whether the arguments are parameters or constants, are evaluated by the result-set size (cardinality) estimator that is part of the Query Optimizer during optimization. For more information, see [Expression Evaluation](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>).

### Best Practices: Using constant folding and compile-time expression evaluation for generating optimal query plans

To make sure you generate optimal query plans, it's best to design queries, stored procedures, and batches so that the Query Optimizer can accurately estimate the selectivity of the conditions in your query, based on statistics about your data distribution. Otherwise, the Query Optimizer must use a default estimate when estimating selectivity.

To make sure that the Cardinality Estimator of the Query Optimizer provides good estimates, you should first make sure that the `AUTO_CREATE_STATISTICS` and `AUTO_UPDATE_STATISTICS` database `SET` options are `ON` (the default setting), or that you have manually created statistics on all columns referenced in a query condition. Then, when you're designing the conditions in your queries, do the following when it's possible:

- Avoid the use of local variables in queries. Instead, use parameters, literals, or expressions in the query.

- Limit the use of operators and functions embedded in a query that contains a parameter to those listed under Compile-Time Expression Evaluation for Cardinality Estimation.

- Make sure that constant-only expressions in the condition of your query are either constant-foldable, or can be evaluated at compilation time.

- If you have to use a local variable to evaluate an expression to be used in a query, consider evaluating it in a different scope than the query. For example, it might be helpful to perform one of the following options:

  - Pass the value of the variable to a stored procedure that contains the query you want to evaluate, and have the query use the procedure parameter instead of a local variable.

  - Construct a string that contains a query based in part on the value of the local variable, and then execute the string by using dynamic SQL (`EXEC` or preferably `sp_executesql`).

  - Parameterize the query and execute it by using `sp_executesql`, and pass the value of the variable as a parameter to the query.
