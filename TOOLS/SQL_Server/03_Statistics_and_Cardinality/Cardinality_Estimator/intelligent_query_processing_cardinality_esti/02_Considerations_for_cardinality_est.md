---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/02_Considerations_for_cardinality_est"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality estimation (CE) feedback - Considerations for cardinality estimation (CE) feedback

[← Understand cardinality estimation (CE) feedback + Cardinality estimation (CE) feedback implementation](<01_Understand_cardinality_estimation.md>) · [Persistence for cardinality estimation (CE) feedback →](<03_Persistence_for_cardinality_estima.md>) · section 2/5 of [Cardinality estimation (CE) feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about query processing feedback features, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- To enable cardinality estimation (CE) feedback, enable database compatibility level 160 for the database you're connected to when executing the query. The Query Store must be enabled and in READ_WRITE mode for every database where CE feedback is used.

- To disable CE feedback at the database level, use the `CE_FEEDBACK` [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql#ce_feedback---on--off-). For example, in the user database:

  ```sql
  ALTER DATABASE SCOPED CONFIGURATION
  SET CE_FEEDBACK = OFF;
  ```

- To disable CE feedback at the query level, use the `DISABLE_CE_FEEDBACK` query hint.

CE feedback activity is visible via the `query_feedback_analysis` and `query_feedback_validation` XEvents.

Hints set by CE feedback can be tracked using the [sys.query_store_query_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-hints-transact-sql) catalog view.

Feedback information can be tracked using the [sys.query_store_plan_feedback](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-feedback) catalog view.

If a query has a query plan forced through Query Store, CE feedback isn't used for that query.

If a query uses hard-coded query hints or is using Query Store hints set by the user, CE feedback isn't used for that query. For more information, see [Query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query) and [Query Store hints](<../../../04_Query_Processing/Query_Store/query_store_hints/_index.md>).

Starting with SQL Server 2022 (16.x), when Query Store for secondary replicas is enabled, CE feedback isn't replica-aware for secondary replicas in availability groups. CE feedback currently only benefits primary replicas. On failover, feedback applied to primary or secondary replicas is lost. The Query Store is available on secondary availability group replicas starting in SQL Server 2025 (17.x). For more information, see [Query Store for readable secondaries](<../../../04_Query_Processing/Query_Store/query_store_for_secondary_replicas/_index.md>).
