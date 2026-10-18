---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/best_practice_with_the_query_store"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for monitoring workloads with Query Store

**Learn page, split into 8 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn best practices for using SQL Server Query Store with your workload, such as using the latest SQL Server Management Studio and Query Performance Insight.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics (dedicated SQL pool only)](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article outlines the best practices for using SQL Server Query Store with your workload.

- For more information on configuring and administering with the Query Store, see [Monitor performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>).
- For information on discovering actionable information and tune performance with the Query Store, see [Tune performance with the Query Store](<../tune_performance_with_the_query_store.md>).
- For information about operating the Query Store in Azure SQL Database, see [Operating the Query Store in Azure SQL Database](<_index.md>).
- In Azure Synapse Analytics, Query Store isn't enabled by default for dedicated SQL pools, but can be enabled. Further configuration options for Query Store aren't supported. For more information, see [Historical query storage and analysis in Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/query-history-storage-analysis).

<a id="SSMS"></a>

## Sections (read in order)

1. [Use the latest SQL Server Management Studio + Use Query Performance Insight in Azure SQL Database](<01_Use_the_latest_SQL_Server_Manageme.md>)
2. [Start with query performance troubleshooting](<02_Start_with_query_performance_troub.md>)
3. [Verify that Query Store collects query data continuously](<03_Verify_that_Query_Store_collects_q.md>)
4. [Avoid using non-parameterized queries](<04_Avoid_using_non_parameterized_quer.md>)
5. [Check the status of forced plans regularly](<05_Check_the_status_of_forced_plans_r.md>)
6. [Use Query Store in mission-critical servers](<06_Use_Query_Store_in_mission_critica.md>)
7. [Use Query Store in Azure SQL Database active geo-replication](<07_Use_Query_Store_in_Azure_SQL_Datab.md>)
8. [Related content](<08_Related_content.md>)
