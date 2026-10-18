---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_memory_grant_fee/05_Considerations_for_memory_grant_fe"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory grant feedback - Considerations for memory grant feedback

[← Enable and disable memory grant feedback features](<04_Enable_and_disable_memory_grant_fe.md>) · [overview ↑](<_index.md>) · section 5/5 of [Memory grant feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about Memory grant feedback, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view your current settings by querying [sys.database_scoped_configurations](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-scoped-configurations-transact-sql).

> **Note**
> This feature won't work if both `BATCH_MODE_MEMORY_GRANT_FEEDBACK` and `ROW_MODE_MEMORY_GRANT_FEEDBACK` are set to `OFF`.

Given feedback data is now persisted in the Query Store, there's some increase in the Query Store usage requirements.

Percentile-based memory grant errs on the side of reducing spills. Because it's no longer based on the last execution-only but on an observation of the several past executions, this could increase memory usage for oscillating workloads with wide variance in memory grant requirements between executions.

Starting with SQL Server 2022 (16.x), when Query Store for secondary replicas is enabled, memory grant feedback is replica-aware for secondary replicas in availability groups. Memory grant feedback can apply feedback differently on a primary replica and on a secondary replica. However, memory grant feedback isn't persisted on secondary replicas, and on failover, the memory grant feedback from the old primary replica is applied to the new primary replica. Any feedback applied to the secondary replica when it becomes the primary replica is lost. The Query Store is available on secondary availability group replicas starting in SQL Server 2025 (17.x). For more information, see [Query Store for readable secondaries](<../../Query_Store/query_store_for_secondary_replicas/_index.md>).

## Related content

- [Intelligent query processing in SQL databases](<../intelligent_query_processing/_index.md>)
- [Intelligent query processing features in detail](<../intelligent_query_processing_details/_index.md>)
- [RECONFIGURE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/reconfigure-transact-sql)
- [Monitor and Tune for Performance](<../../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/monitor_and_tune_for_performance.md>)
- [ALTER DATABASE SCOPED CONFIGURATION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql)
