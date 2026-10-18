---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_usage_scenarios/03_A_B_testing"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store Usage Scenarios - A/B testing

[← Identify and tune top resource consuming queries](<02_Identify_and_tune_top_resource_con.md>) · [Keep performance stability during upgrade →](<04_Keep_performance_stability_during.md>) · section 3/5 of [Query Store Usage Scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how Query Store can be used to track and ensure predictable workload performance. Consider several examples in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Query Store to compare workload performance before and after the application changes. 

The following list contains several examples where you can use Query Store to assess impact of the environment or application change to the workload performance:  
  
-   Rolling out new application version.  
  
-   Adding new hardware to the server.  
  
-   Creating missing indexes on tables referenced by expensive queries.  
  
-   Applying filtering policy for row-level security. For more information, see [Optimizing Row Level Security with Query Store](https://learn.microsoft.com/en-us/archive/blogs/sqlsecurity/optimizing-rls-performance-with-the-query-store).  
  
-   Adding temporal system-versioning to tables that are frequently modified by your OLTP applications.  
  
In any of these scenarios apply the following workflow:  
  
1.  Run your workload with the Query Store before the planned change to generate performance baseline.  
  
2.  Apply application change at the controlled moment in time.  
  
3.  Continue running the workload long enough to generate performance image of the system after the change  
  
4.  Compare results from #1 and #3.  
  
    1.  Open **Overall Database Consumption** to determine impact to the entire database.  
  
    2.  Open **Top Resource Consuming Queries** (or run your own analysis using Transact-SQL) to analyze impact of the change to the most important queries.  
  
5.  Decide whether to keep the change or perform roll back in case when new performance is unacceptable.  
  
The following illustration shows Query Store analysis (step 4) in case of missing index creation. Open **Top Resource Consuming Queries** / Plan summary pane to get this view for the query that should be affected by the index creation:  
  
![Screenshot showing the Query Store analysis (step 4) in case of missing index creation.](<../../../_media/query_store_usage_3_fa53db.png>)  
  
Additionally, you can compare plans before and after index creation by rendering them side by side. ("Compare the plans for the selected query in a separate window" toolbar option, which is marked with red square on the toolbar.)  
  
![Screenshot showing the Query Store and the Compare the plans for the selected query in a separate window toolbar option.](<../../../_media/query_store_usage_4_db44de.png>)  
  
Plan before index creation (plan_id  = 1, above) has missing index hint and you can inspect that Clustered Index Scan was the most expensive operator in the query (red rectangle).  
  
Plan after missing index creation (plan_id  = 15, below) now has Index Seek (Nonclustered) which reduces the overall cost of the query and improves it performance (green rectangle).  
  
Based on analysis you would likely keep the index as query performance has been improved.
