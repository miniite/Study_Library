---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/07_Examples_of_CE_improvements"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - Examples of CE improvements

[← Constant folding and expression evaluation during Cardinality Estimation](<06_Constant_folding_and_expression_ev.md>) · [Related content →](<08_Related_content.md>) · section 7/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes example queries that benefit from the enhancements implemented in the CE in recent releases. This is background information that doesn't call for specific action on your part.

### Example A. CE understands maximum value might be higher than when statistics were last gathered

Suppose statistics were last gathered for `OrderTable` on `2016-04-30`, when the maximum `OrderAddedDate` was `2016-04-30`. The CE 120 (and above version) understands that columns in `OrderTable`, which have *ascending* data might have values larger than the maximum recorded by the statistics. This understanding improves the query plan for Transact-SQL `SELECT` statements such as the following.

```sql
SELECT CustomerId, OrderAddedDate
FROM OrderTable
WHERE OrderAddedDate >= '2016-05-01';
```

### Example B. CE understands that filtered predicates on the same table are often correlated

In the following `SELECT` we see filtered predicates on `Model` and `ModelVariant`. We intuitively understand that when `Model` is 'Xbox' there's a chance the `ModelVariant` is 'One', given that Xbox has a variant called One.

Starting with CE 120, SQL Server understands there might be a correlation between the two columns on the same table, `Model` and `ModelVariant`. The CE makes a more accurate estimation of how many rows will be returned by the query, and the [query optimizer](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>) generates a more optimal plan.

```sql
SELECT Model, Purchase_Price
FROM dbo.Hardware
WHERE Model = 'Xbox' AND
ModelVariant = 'Series X';
```

### Example C. CE no longer assumes any correlation between filtered predicates from different tables

Extensive new research on modern workloads and actual business data reveals that predicate filters from different tables usually don't correlate with each other. In the following query, the CE assumes there's no correlation between `s.type` and `r.date`. Therefore the CE makes a lower estimate of the number of rows returned.

```sql
SELECT s.ticket, s.customer, r.store
FROM dbo.Sales AS s
CROSS JOIN dbo.Returns AS r
WHERE s.ticket = r.ticket AND
s.type = 'toy' AND
r.date = '2016-05-11';
```
