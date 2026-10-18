---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/best_practice_with_the_query_store/07_Use_Query_Store_in_Azure_SQL_Datab"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for monitoring workloads with Query Store - Use Query Store in Azure SQL Database active geo-replication

[← Use Query Store in mission-critical servers](<06_Use_Query_Store_in_mission_critica.md>) · [Related content →](<08_Related_content.md>) · section 7/8 of [Best practices for monitoring workloads with Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn best practices for using SQL Server Query Store with your workload, such as using the latest SQL Server Management Studio and Query Performance Insight.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query Store on a secondary active geo-replica of Azure SQL Database will be a read-only copy of the activity on the primary replica.

Avoid mismatched tiers with Azure SQL Database geo-replication. A secondary database should be at or near the same compute size of the primary database, and in the same service tier of the primary database. Look for the HADR_THROTTLE_LOG_RATE_MISMATCHED_SLO wait type in [sys.dm_db_wait_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-wait-stats-azure-sql-database), which indicates transaction log rate throttling on the primary replica due to secondary lag.

For more on estimating and configuring the size of the secondary Azure SQL database of active geo-replication, see [Configuring secondary database](https://learn.microsoft.com/en-us/azure/azure-sql/database/active-geo-replication-overview#configuring-secondary-database).

<a id="Configure"></a>
<a id="set-the-optimal-query-store-capture-mode"></a>
<a id="keep-the-most-relevant-data-in-query-store"></a>
<a id="QueryStoreOptions"></a>

## Keep Query Store adjusted to your workload

Best practices and recommendations for configuring and managing Query Store have been expanded in this article: [Best practices for managing the Query Store](<../manage_the_query_store/_index.md>).
