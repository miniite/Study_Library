---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/25_Execution_plan_caching_and_reuse_P"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Parameter sensitivity

[← Execution plan caching and reuse - Prepare SQL statements](<24_Execution_plan_caching_and_reuse_P.md>) · [Execution plan caching and reuse - Local variables and cardinality estimates →](<26_Execution_plan_caching_and_reuse_L.md>) · section 25/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Parameter sensitivity, also known as *parameter sniffing*, refers to a process where the Database Engine *sniffs* the current parameter values during compilation or recompilation, and passes them to the Query Optimizer to potentially help generate more efficient query execution plans.

Parameter values are sniffed during compilation or recompilation for the following types of batches:

- Stored procedures
- Queries submitted via `sp_executesql`
- Prepared queries

For more information about troubleshooting parameter sniffing issues, see:

- [Investigate and resolve parameter-sensitive issues](https://learn.microsoft.com/en-us/troubleshoot/sql/performance/troubleshoot-high-cpu-usage-issues#step-5-investigate-and-resolve-parameter-sensitive-issues)
- [Use explicit parameters for plan reuse](#use-explicit-parameters-for-plan-reuse)
- [Parameter Sensitive Plan optimization](<../../Parameter_Sensitivity/parameter_sensitive_plan_optimization/_index.md>)
- [Troubleshoot queries with parameter sensitive query execution plan issues in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/identify-query-performance-issues#parameter-sensitivity)
- [Troubleshoot queries with parameter sensitive query execution plan issues in Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/identify-query-performance-issues#parameter-sensitivity)

When a query in the Database Engine uses the `OPTION (RECOMPILE)` hint, the Query Optimizer turns parameter and local variables into compile-time constants that can be constant folded and reduced to literals. During compilation, the optimizer knows and can use the current runtime values of parameters and local variables as they exist immediately prior to that statement. The `OPTION (RECOMPILE)` hint allows the optimizer to generate a more optimal query plan tailored to the specific values and to take advantage of the best underlying indexes at run time. For parameters, this process refers not to the values originally passed to the batch or stored procedure, but to their values at the time of recompilation. These values might be modified within the procedure before reaching the statement that includes `RECOMPILE`. This behavior can improve performance for queries with highly variable or skewed input data, at the cost of compiling the query every time it executes. This cost can be high. Avoid using the `RECOMPILE` hint without assessing its impact on the entire workload.

<a id="local-variables"></a>
