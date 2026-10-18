---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/26_Execution_plan_caching_and_reuse_L"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Local variables and cardinality estimates

[← Execution plan caching and reuse - Parameter sensitivity](<25_Execution_plan_caching_and_reuse_P.md>) · [Parallel query processing →](<27_Parallel_query_processing.md>) · section 26/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a query uses local variables, the Database Engine can't sniff their values at compile time, so it estimates cardinality using available statistics or heuristics. If statistics exist, it typically uses the **All Density** value (also known as *average density*) from the statistical histogram to estimate how many rows match the predicate. However, if no statistics are available for the column, the Database Engine falls back on heuristic estimates, such as assuming 10% selectivity for equality predicates, and 30% for inequalities and ranges. These estimates might lead to less accurate execution plans. Here's an example of a query that uses a local variable.

```sql
DECLARE @ProductId AS INT = 100;

SELECT *
FROM Products
WHERE ProductId = @ProductId;
```

In this case, the Database Engine doesn't use the value 100 to optimize the query. It uses a general estimate.
