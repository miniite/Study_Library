---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_usage_scenarios/01_Pinpoint_and_fix_queries_with_plan"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store Usage Scenarios - Pinpoint and fix queries with plan choice regressions

[← overview](<_index.md>) · [Identify and tune top resource consuming queries →](<02_Identify_and_tune_top_resource_con.md>) · section 1/5 of [Query Store Usage Scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how Query Store can be used to track and ensure predictable workload performance. Consider several examples in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During its regular query execution, Query Optimizer may decide to choose a different plan because important inputs became different: data cardinality has changed, indexes have been created, altered, or dropped, statistics have been updated, etc. Usually, the new plan is better, or about the same than the plan used previously. However, there are cases when new plan is significantly worse - this situation is referred to as plan choice change regression. Prior to Query Store, it was an issue difficult to identify and fix as SQL Server did not provide built-in data store, for users to look at for execution plans that were used over time.  
  
 With the Query Store, you can quickly:  
  
-   Identify all queries which execution metrics have been degraded, in the period of time of interest (last hour, day, week, etc.). Use **Regressed Queries** in SQL Server Management Studio to speed up your analysis.  
  
-   Among the regressed queries, it's easy to find those queries that had multiple plans and which degraded because of the bad plan choice. Use **Plan Summary** pane in **Regressed Queries** to visualize all plans for a regressed query and their query performance over time.  
  
-   Force the previous plan from the history, if it proved to be better. Use **Force Plan** button in **Regressed Queries** to force selected plan for the query.  
  
 ![Screenshot of the Query Store showing a plan summary.](<../../../_media/query_store_usage_1_ac3122.png>)  
  
 For detailed description of the scenario refer to [Query Store: A flight data recorder for your database](https://azure.microsoft.com/blog/query-store-a-flight-data-recorder-for-your-database/) blog.
