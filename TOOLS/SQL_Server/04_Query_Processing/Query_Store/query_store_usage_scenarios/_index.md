---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_usage_scenarios"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store Usage Scenarios

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Query Store can be used to track and ensure predictable workload performance. Consider several examples in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics (dedicated SQL pool only)](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Query Store can be used in wide set of scenarios when tracking and ensuring predictable workload performance is critical. Here are some examples you can consider:  
  
-   Pinpoint and fix queries with plan choice regressions  
-   Identify and tune top resource consuming queries  
-   A/B testing  
-   Keep performance stability during the upgrade to newer SQL Server  
-   Identify and improve ad hoc workloads  

- For more information on configuring and administering with the Query Store, see [Monitoring performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>).
- For information on discovering actionable information and tune performance with the Query Store, see [Tuning performance by using the Query Store](<../tune_performance_with_the_query_store.md>).
- For information about operating the Query Store in Azure SQL Database, see [Operating the Query Store in Azure SQL Database](<../best_practice_with_the_query_store/_index.md>).

## Sections (read in order)

1. [Pinpoint and fix queries with plan choice regressions](<01_Pinpoint_and_fix_queries_with_plan.md>)
2. [Identify and tune top resource consuming queries](<02_Identify_and_tune_top_resource_con.md>)
3. [A/B testing](<03_A_B_testing.md>)
4. [Keep performance stability during upgrade](<04_Keep_performance_stability_during.md>)
5. [Identify and improve ad hoc workloads](<05_Identify_and_improve_ad_hoc_worklo.md>)
