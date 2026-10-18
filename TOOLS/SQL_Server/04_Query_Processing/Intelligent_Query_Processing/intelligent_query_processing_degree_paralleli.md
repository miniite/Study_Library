---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_degree_paralleli"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Degree of parallelism (DOP) feedback

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Degree of parallelism (DOP) feedback, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Degree of parallelism (DOP) feedback improves query performance by identifying parallelism inefficiencies for repeating queries, based on elapsed time and waits. 

DOP feedback is part of the [intelligent query processing](<intelligent_query_processing/_index.md>) family of features, and addresses suboptimal usage of parallelism for repeating queries. This scenario helps with optimizing resource usage and improving scalability of workloads, when excessive parallelism can cause performance issues. 

Instead of incurring in the pains of an all-encompassing default or manual adjustments to each query, DOP feedback self-adjusts DOP to avoid these issues.

DOP feedback is available for queries that operate in the database compatibility level 160 (introduced with SQL Server 2022 (16.x)) or higher versions, in Azure SQL Database, Azure SQL Managed Instance (with the **SQL Server 2025** or **Always-up-to-date** [update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy)), and SQL database in Fabric. 

For other query feedback features, see [Memory grant feedback](<intelligent_query_processing_memory_grant_fee/_index.md>) and [Cardinality estimation (CE) feedback](<../../03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/_index.md>).

## Degree of parallelism (DOP) feedback avoids excess parallelism

Instead of incurring in the pains of an all-encompassing default or manual adjustments to each query, DOP feedback self-adjusts DOP to avoid excess parallelism. If parallelism usage is deemed inefficient, DOP feedback lowers the DOP for the next execution of the query, from whatever is the configured DOP, and verify if it helps.

Parallelism is often beneficial for reporting and analytical queries, or queries that otherwise handle large amounts of data. Conversely, OLTP-centric queries that are executed in parallel could experience performance issues when the time spent coordinating all threads outweighs the advantages of using a parallel plan. For more information, see [parallel plan execution](<../Query_Optimizer/query_processing_architecture_guide/27_Parallel_query_processing.md#parallel-query-processing>).

- To enable DOP feedback, enable the `DOP_FEEDBACK` [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql#dop_feedback---on--off-) in a database. For example, in the user database:

    ```sql
    ALTER DATABASE SCOPED CONFIGURATION SET DOP_FEEDBACK = ON;
    ```

- To disable DOP feedback at the database level, use the `DOP_FEEDBACK` [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql#ce_feedback---on--off-). For example, in the user database:

    ```sql
    ALTER DATABASE SCOPED CONFIGURATION SET DOP_FEEDBACK = OFF;
    ```

- To disable DOP feedback at the query level, use the `DISABLE_DOP_FEEDBACK` query hint.

The Query Store must be enabled for every database where DOP feedback is used, and in the "Read write" state. Feedback will be persisted in the [sys.query_store_plan_feedback](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-feedback) catalog view when we reach a stable degree of parallelism feedback value.

Only verified feedback is persisted. If the adjusted DOP results in a performance regression, DOP feedback will go back to the last known good DOP. In this context, a user canceled query is also perceived as a regression. The DOP feedback doesn't recompile plans.

Stable feedback is reverified upon plan recompilation and might readjust up or down, but never higher than the MAXDOP setting (including a MAXDOP hint).

Starting with SQL Server 2022 (16.x), when Query Store for secondary replicas is enabled, DOP feedback is also replica-aware for secondary replicas in availability groups. DOP feedback can apply feedback differently on a primary replica and on a secondary replica. However, DOP feedback is not persisted on secondary replicas, and on failover, the DOP feedback from the old primary replica is not applied to the new primary replica. On failover, feedback applied to primary or secondary replicas is lost. The Query Store is available on secondary availability group replicas starting in SQL Server 2025 (17.x). For more information, see [Query Store for secondary replicas](<../Query_Store/query_store_for_secondary_replicas/_index.md>).

### Degree of parallelism (DOP) feedback implementation

Degree of parallelism (DOP) feedback identifies parallelism inefficiencies for repeating queries, based on elapsed time and waits. If parallelism usage is deemed inefficient, DOP feedback will lower the DOP for the next execution of the query, from whatever is the configured DOP, and verify if it helps.

To assess query eligibility, the adjusted query elapsed time is measured over a few executions. The total elapsed time for each query is adjusted by ignoring Buffer Latch, Buffer IO, and Network IO waits which are external to the parallel query execution. The goal of the DOP feedback feature is to increase overall concurrency and reduce waits significantly, even if it slightly increases query elapsed time.

Only verified feedback is persisted. If the adjusted DOP results in a performance regression, DOP feedback will go back to the last known good DOP. In this context, a user canceled query is also perceived as a regression.

> **Note**
> DOP feedback doesn't recompile plans.

### Degree of parallelism (DOP) feedback considerations

DOP feedback is not enabled by default in SQL Server 2022 (16.x). 

Minimum DOP for any query adjusted with DOP feedback is 2. Serial executions are out of scope for DOP feedback.

Feedback information can be tracked using the [sys.query_store_plan_feedback](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-feedback) catalog view.

If a query has a query plan forced through Query Store, DOP feedback can still be used for that query.

Currently, DOP feedback is not compatible with query hints. For more information, see [Hints (Transact-SQL) - Query](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query) and [Query Store hints](<../Query_Store/query_store_hints/_index.md>).

#### <a id="extended-events-for-dop-feedback"></a> Extended events for degree of parallelism (DOP) feedback

The following XEs are available for degree of parallelism (DOP) feedback:

- `dop_feedback_eligible_query`: Occurs when the query plan becomes eligible for DOP feedback.  Additional events might fire if a recompile or SQL Server instance restart occurs.
- `dop_feedback_provided`: Occurs when a DOP feedback provided data for a given query.  This event contains baseline statistics when feedback provided for first time and previous feedback statistics when subsequent feedback is provided.
- `dop_feedback_validation`: Occurs when validation occurs for the query runtime stats against a baseline or previous feedback stats.
- `dop_feedback_stabilized`: Occurs when DOP feedback is stabilized for a query.  
- `dop_feedback_reverted`: Occurs when a DOP feedback is reverted.  The event fires when feedback validation fails on the first feedback provided.  The system will revert back to no feedback state.
- `dop_feedback_analysis_stopped` : Occurs when the DOP feedback analysis is stopped for a query.
- `dop_feedback_reassessment_failed` : Occurs when the DOP feedback reassesses a previously persisted feedback choice, but found the persisted value to no longer be valid. This state restarts the feedback loop.

### Persistence for degree of parallelism (DOP) feedback

If the DOP feedback mechanism finds that the new degree of parallelism is good, this optimization is persisted inside the Query Store and will be applied appropriately to a query for future executions.

This feature was introduced in SQL Server 2022 (16.x), and is available for queries that operate in the database compatibility level 160 or higher, or the `QUERY_OPTIMIZER_COMPATIBILITY_LEVEL_n` hint of 160 and higher, and when Query Store is enabled for the database and is in a "read write" state.

## Related content

- [Smarter Parallelism: Degree of parallelism feedback in SQL Server 2025](https://techcommunity.microsoft.com/blog/sqlserver/smarter-parallelism-degree-of-parallelism-feedback-in-sql-server-2025/4431318)
- [Intelligent Query Processing: degree of parallelism feedback](https://cloudblogs.microsoft.com/sqlserver/2022/10/20/intelligent-query-processing-degree-of-parallelism-feedback/)
- [Intelligent query processing in SQL databases](<intelligent_query_processing/_index.md>)
- [Server configuration: max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option)
- [Cardinality Estimation (SQL Server)](<../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>)
- [RECONFIGURE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/reconfigure-transact-sql)
- [Configure parallel index operations](<../../02_Indexing/Index_Maintenance/configure_parallel_index_operations.md>)
- [ALTER DATABASE SCOPED CONFIGURATION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql)
