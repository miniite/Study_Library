---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor performance by using the Query Store

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Query Store provides insight on query plan choice and performance for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and Azure Synapse Analytics. Query Store captures history of queries, plans, and runtime statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics (dedicated SQL pool only)](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The Query Store feature provides you with insight on query plan choice and performance for SQL Server, Azure SQL Database, Fabric SQL database, Azure SQL Managed Instance, and Azure Synapse Analytics. The Query Store simplifies performance troubleshooting by helping you quickly find performance differences caused by query plan changes. Query Store automatically captures a history of queries, plans, and runtime statistics, and retains these for your review. It separates data by time windows so you can see database usage patterns and understand when query plan changes happened on the server.

You can configure Query Store using the [ALTER DATABASE SET options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options) option.

- For information about operating the Query Store in Azure SQL Database, see [Operating the Query Store in Azure SQL Database](<../best_practice_with_the_query_store/_index.md>).
- For information on discovering actionable information and tune performance with the Query Store, see [Tune performance with the Query Store](<../tune_performance_with_the_query_store.md>).
- For information on shaping query plans without changing application code, see [Query Store hints](<../query_store_hints/_index.md>).

> **Important**
> If you're using Query Store for just in time workload insights in SQL Server 2016 (13.x), plan to install the performance scalability fixes in [KB 4340759](https://support.microsoft.com/help/4340759) as soon as possible.

<a id="Enabling"></a>

## Sections (read in order)

1. [Enable the Query Store](<01_Enable_the_Query_Store.md>)
2. [Information in the Query Store](<02_Information_in_the_Query_Store.md>)
3. [Query Store for secondary replicas](<03_Query_Store_for_secondary_replicas.md>)
4. [Use the Regressed Queries feature](<04_Use_the_Regressed_Queries_feature.md>)
5. [Find waiting queries](<05_Find_waiting_queries.md>)
6. [Related views, functions, and procedures](<06_Related_views_functions_and_proced.md>)
7. [Related content](<07_Related_content.md>)
