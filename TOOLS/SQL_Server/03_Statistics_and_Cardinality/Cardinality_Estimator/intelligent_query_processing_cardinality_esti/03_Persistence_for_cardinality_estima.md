---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/03_Persistence_for_cardinality_estima"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality estimation (CE) feedback - Persistence for cardinality estimation (CE) feedback

[← Considerations for cardinality estimation (CE) feedback](<02_Considerations_for_cardinality_est.md>) · [Known issues with cardinality estimation (CE) feedback →](<04_Known_issues_with_cardinality_esti.md>) · section 3/5 of [Cardinality estimation (CE) feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about query processing feedback features, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: SQL Server 2022 (16.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance.

Cardinality estimation (CE) feedback can detect scenarios when the row goal optimization should be persisted, and keep this change by persisting it in the Query Store in the form of a Query Store hint. The new optimization is used for future executions of the query. CE feedback persists other scenarios outside of row goal optimization query patterns, as detailed in [feedback scenarios](#cardinality-estimation-ce-feedback-scenarios). CE feedback currently handles predicate selectivity scenarios that are used by the CE's correlation model, and join predicate scenarios that are handled by the CE's containment model.

This feature was introduced in SQL Server 2022 (16.x), however this performance enhancement is available for queries that operate in the database compatibility level 160 or higher, or the `QUERY_OPTIMIZER_COMPATIBILITY_LEVEL_n` hint of 160 and higher, and when Query Store is enabled for the database and is in a "read write" state.
