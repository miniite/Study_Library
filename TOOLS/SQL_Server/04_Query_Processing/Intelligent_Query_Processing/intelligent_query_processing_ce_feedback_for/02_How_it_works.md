---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_ce_feedback_for/02_How_it_works"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality estimation (CE) feedback for expressions - How it works

[← Use CE feedback for expressions](<01_Use_CE_feedback_for_expressions.md>) · [Telemetry and monitoring →](<03_Telemetry_and_monitoring.md>) · section 2/3 of [Cardinality estimation (CE) feedback for expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Describes the CE feedback for expressions feature in SQL Server 2025.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While fingerprints aren't a new concept with the SQL Server Database Engine, a *fingerprint* in the context of the feedback for expressions feature refers to the combination of the computed signatures from within an expression. For example, a business analyst in a fictitious business might wish to obtain information about any of their customers' orders where those customers spent more than $10,000. A select statement that involves gathering data from a Customers table that is also joining to an Orders table might be one way to view this type of data:

```sql
SELECT *
FROM Customer AS C
     INNER JOIN Orders AS O
         ON C.custkey = O.o_custkey
WHERE O.o_totalprice > 10000;
```

For this query, the query optimizer might choose to get data from each table - `Customer`, followed by `Orders`, select all of the associated columns from both tables, and *join* the data (with a filter) where the `totalprice` of an order is greater than $10,000.
Each logical expression such as a filter or join within a query plan generates a signature that contributes to a fingerprint. CE Feedback for expressions uses these fingerprints to learn and apply feedback across queries that share similar subexpressions, even if the overall query structure is different.

The feature focuses on expressions with consistent cardinality overestimation/underestimation across queries. It analyzes two different workload patterns that are currently not eligible for CE feedback:

- Workloads without repeated executions, but with repeated expression patterns. For example, a commonly used join pattern.

- Queries in which one part of the query might benefit from a different CE model than another portion of the same query. For example, the join between tables `A` and `B` might require simple containment, and the join between tables `C` and `D`, which might require base containment.

The feedback for expressions feature applies filter and join assumptions to correct misestimation issues, such as:

Filters:

- `ASSUME_MIN_SELECTIVITY_FOR_FILTER_ESTIMATES`
- `ASSUME_PARTIAL_CORRELATION_FOR_FILTER_ESTIMATES`
- `ASSUME_FULL_INDEPENDENCE_FOR_FILTER_ESTIMATES`

Joins:

- `ASSUME_JOIN_PREDICATE_DEPENDS_ON_FILTERS`
- Base containment assumption (no hint should need to be passed)

These assumptions reflect different CE model strategies, such as containment and independence. For more conceptual background, see [Cardinality Estimation Feedback Explained by Kate Smith](https://techcommunity.microsoft.com/blog/azuresqlblog/cardinality-estimation-feedback-explained-by-kate-smith-akatesmith/4197930) and [Cardinality Estimation for Correlated Columns in SQL Server 2016](https://techcommunity.microsoft.com/blog/sqlserver/cardinality-estimation-for-correlated-columns-in-sql-server-2016/384467).

### Hint lifecycle

Feedback hints progress through the following states:

- Monitoring: The system observes repeated executions of a subexpression and tracks whether cardinality misestimation persists.
- Applying: If misestimation continues, a feedback hint could be generated and applied during query compilation to adjust the CE model.
- Blocked: If the applied hint results in a suboptimal cardinality estimate, it's blocked from future use.

This lifecycle ensures that feedback is only applied when beneficial and avoids regression in estimation quality.

### Regression protection

CE feedback for expressions includes regression protection. If a hint causes a worse cardinality estimate than before, it's blocked. However, this protection is limited to cardinality estimation and doesn't evaluate query execution time. For execution/runtime related regressions, [automatic plan correction](<../../Automatic_Tuning/automatic_tuning/02_Automatic_plan_correction.md#automatic-plan-correction>) might intervene. If the automatic plan correction feature isn't enabled, actions that the feature would take are recorded and available by querying the [sys.dm_db_tuning_recommendations](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-tuning-recommendations-transact-sql#example-2)
dynamic management view.
