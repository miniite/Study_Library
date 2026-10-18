---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/02_Use_Query_Store_to_assess_the_CE_v"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - Use Query Store to assess the CE version

[← Versions of the CE](<01_Versions_of_the_CE.md>) · [Use extended events to assess the CE version →](<03_Use_extended_events_to_assess_the.md>) · section 2/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starting with SQL Server 2016 (13.x), the Query Store is a handy tool for examining the performance of your queries. Once Query Store is enabled, it will begin to track query performance over time, even if execution plans change. Monitor Query Store for high-cost or regressed query performance. For more information, see [Monitor performance by using the Query Store](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>).

If preparing for an upgrade to SQL Server or promoting a database compatibility level in any SQL Server platform, consider [Upgrade databases using the Query Tuning Assistant](<../../../04_Query_Processing/Tuning_Methodology/upgrade_dbcompat_using_qta/_index.md>), which can help compare query performance in two different compatibility levels.

> **Important**
> Ensure the Query Store is correctly configured for your database and workload. For more information, see [Best practices for monitoring workloads with Query Store](<../../../04_Query_Processing/Query_Store/best_practice_with_the_query_store/_index.md>).
