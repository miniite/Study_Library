---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_usage_scenarios/02_Identify_and_tune_top_resource_con"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store Usage Scenarios - Identify and tune top resource consuming queries

[← Pinpoint and fix queries with plan choice regressions](<01_Pinpoint_and_fix_queries_with_plan.md>) · [A/B testing →](<03_A_B_testing.md>) · section 2/5 of [Query Store Usage Scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how Query Store can be used to track and ensure predictable workload performance. Consider several examples in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Although your workload may generate thousands of queries, typically only a handful of them actually use the most of the system resources and therefore require your attention. Among top resource consuming queries, you'll typically find queries that have either regressed or those that can be improved with additional tuning.  
  
 The easiest way to start exploration is to open **Top Resource Consuming Queries** in Management Studio. User interface is separated into three panes: A histogram representing top resource consuming queries (left), a plan summary for selected query (right) and visual query plan for selected plan (bottom). Select **Configure** to control how many queries you want to analyze and the time interval of interest. Additionally, you can choose between different resource consumption dimensions (duration, CPU, memory, IO, number of executions) and the baseline (Average, Min, Max, Total, Standard Deviation).  
  
 ![Screenshot of the Query Store showing that you can identify and tune top resource consuming queries.](<../../../_media/query_store_usage_2_1b7bf1.png>)  
  
 Look at the plan summary on the right to analyze the execution history and learn about the different plans and their runtime statistics. Use the bottom pane to examine the different plans or to compare them visually, rendered side by side (use the Compare button).  
  
When you identify a query with suboptimal performance, your action depends on the nature of the problem:  
  
1.  If the query was executed with multiple plans and the last plan is significantly worse than previous plan, you can use the plan forcing mechanism to ensure SQL Server will use the optimal plan for future executions  
  
2.  Check if the optimizer is suggesting any missing indexes in XML plan. If yes, create the missing index and use the Query Store to evaluate query performance after the index creation  
  
3.  Make sure that the statistics are up-to-date for the underlying tables used by the query.  
  
4.  Make sure that indexes used by the query are defragmented.  
  
5.  Consider rewriting expensive query. For example, take advantages of query parameterization and reduce usage of dynamic SQL. Implement optimal logic when read the data (apply data filtering on database side, not on application side).
