---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/01_Versions_of_the_CE"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - Versions of the CE

[← overview](<_index.md>) · [Use Query Store to assess the CE version →](<02_Use_Query_Store_to_assess_the_CE_v.md>) · section 1/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In 1998, a major update of the CE was part of SQL Server 7.0, for which the compatibility level was 70. This version of the CE model is set on four basic assumptions:

- **Independence:** Data distributions on different columns are assumed to be independent of each other, unless correlation information is available and usable.
- **Uniformity:** Distinct values are evenly spaced and that they all have the same frequency. More precisely, within each [histogram](<../../Statistics_Objects/statistics/01_Components_and_concepts.md#histogram>) step, distinct values are evenly spread and each value has same frequency.
- **Containment (Simple):** Users query for data that exists. For example, for an equality join between two tables, factor in the predicates selectivity<sup>1</sup> in each input histogram, before joining histograms to estimate the join selectivity.
- **Inclusion:** For filter predicates where `Column = Constant`, the constant is assumed to actually exist for the associated column. If a corresponding histogram step is non-empty, one of the step's distinct values is assumed to match the value from the predicate.

  <sup>1</sup> Row count that satisfies the predicate.

Subsequent updates started with SQL Server 2014 (12.x), meaning compatibility levels 120 and above. The CE updates for levels 120 and above incorporate updated assumptions and algorithms that work well on modern data warehousing and on OLTP workloads. From the CE 70 assumptions, the following model assumptions were changed starting with CE 120:

- **Independence** becomes **Correlation:** The combination of the different column values isn't necessarily independent. This might resemble more real-life data querying.
- **Simple Containment** becomes **Base Containment:** Users might query for data that doesn't exist. For example, for an equality join between two tables, we use the base tables histograms to estimate the join selectivity, and then factor in the predicates selectivity.
