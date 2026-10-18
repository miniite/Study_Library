---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/best_practice_with_the_query_store/02_Start_with_query_performance_troub"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for monitoring workloads with Query Store - Start with query performance troubleshooting

[← Use the latest SQL Server Management Studio + Use Query Performance Insight in Azure SQL Database](<01_Use_the_latest_SQL_Server_Manageme.md>) · [Verify that Query Store collects query data continuously →](<03_Verify_that_Query_Store_collects_q.md>) · section 2/8 of [Best practices for monitoring workloads with Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn best practices for using SQL Server Query Store with your workload, such as using the latest SQL Server Management Studio and Query Performance Insight.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The troubleshooting workflow with Query Store is simple, as shown in the following diagram:

![Diagram of Query Store troubleshooting: Enable Query Store, Let Query Store collect the data, Pinpoint and fix problematic queries.](<../../../_media/query_store_troubleshooting_5f7c20.png>)

Enable Query Store by using Management Studio, as described in the previous section, or execute the following Transact-SQL statement:

```sql
ALTER DATABASE [DatabaseOne]
    SET QUERY_STORE = ON;
```

It takes some time until Query Store collects the data set that accurately represents your workload. Usually, one day is enough even for very complex workloads. However, you can start exploring the data and identify queries that need your attention immediately after you enable the feature. Go to the Query Store subfolder under the database node in Object Explorer of Management Studio to open troubleshooting views for specific scenarios.

Management Studio Query Store views operate with the set of execution metrics, each expressed as any of the following statistic functions:

| SQL Server version | Execution metric | Statistic function |
| --- | --- | --- |
| SQL Server 2016 (13.x) | CPU time, Duration, Execution count, Logical reads, Logical writes, Memory consumption, Physical reads, CLR time, Degree of parallelism (DOP), and Row count | Average, Maximum, Minimum, Standard Deviation, Total |
| SQL Server 2017 (14.x) | CPU time, Duration, Execution count, Logical reads, Logical writes, Memory consumption, Physical reads, CLR time, Degree of parallelism, Row count, Log memory, `tempdb` memory, and Wait times | Average, Maximum, Minimum, Standard Deviation, Total |

The following graphic shows how to locate Query Store views:

![Screenshot from SSMS showing the location of the Query Store views.](<../../../_media/object_explorer_query_store_c1486e.png>)

The following table explains when to use each of the Query Store views:

| SQL Server Management Studio view | Scenario |
| --- | --- |
| **Regressed Queries** | Pinpoint queries for which execution metrics have recently regressed (for example, changed to worse).<br />Use this view to correlate observed performance problems in your application with the actual queries that need to be fixed or improved. |
| **Overall Resource Consumption** | Analyze the total resource consumption for the database for any of the execution metrics.<br />Use this view to identify resource patterns (daily vs. nightly workloads) and optimize overall consumption for your database. |
| **Top Resource Consuming Queries** | Choose an execution metric of interest, and identify queries that had the most extreme values for a provided time interval.<br />Use this view to focus your attention on the most relevant queries that have the biggest effect on database resource consumption. |
| **Queries With Forced Plans** | Lists previously forced plans using Query Store.<br />Use this view to quickly access all currently forced plans. |
| **Queries With High Variation** | Analyze queries with high-execution variation as it relates to any of the available dimensions, such as Duration, CPU time, IO, and Memory usage, in the desired time interval.<br />Use this view to identify queries with widely variant performance that can be affecting user experience across your applications. |
| **Query Wait Statistics** | Analyze wait categories that are most active in a database and which queries contribute most to the selected wait category.<br />Use this view to analyze wait statistics and identify queries that might be affecting user experience across your applications.<br /><br />Applies to: Starting with SQL Server Management Studio v18.0 and SQL Server 2017 (14.x). |
| **Tracked Queries** | Track the execution of the most important queries in real time. Typically, you use this view when you have queries with forced plans and you want to make sure that query performance is stable. |

> **Tip**
> For a detailed description of how to use Management Studio to identify the top resource-consuming queries and fix those that regressed due to the change of a plan choice, see [Query Store @Azure Blogs](https://azure.microsoft.com/blog/query-store-a-flight-data-recorder-for-your-database/).

When you identify a query with suboptimal performance, your action depends on the nature of the problem.

- If the query was executed with multiple plans and the last plan is significantly worse than the previous plan, you can use the plan forcing mechanism to force it. SQL Server tries to force the plan in the optimizer. If plan forcing fails, an XEvent is fired and the optimizer is instructed to optimize in the normal way.

![Screenshot from SSMS of the Query Store force plan button.](<../../../_media/query_store_force_plan_476e11.png>)

  > **Note**
  > The previous graphic might feature different shapes for specific query plans, with the following meanings for each possible status:<br />
  >
  > |Shape|Meaning|
  > |-------------------|-------------|
  > |Circle|Query completed, which means that a regular execution successfully finished.|
  > |Square|Canceled, which means that a client-initiated aborted execution.|
  > |Triangle|Failed, which means that an exception aborted execution.|
  >
  > Also, the size of the shape reflects the query execution count within the specified time interval. The size increases with a higher number of executions.

- You might conclude that your query is missing an index for optimal execution. This information is surfaced within the query execution plan. Create the missing index, and check the query performance by using Query Store.

![Screenshot from SSMS of a Query Store plan, with the missing index notification highlighted.](<../../../_media/query_store_show_plan_ff86b8.png>)

If you run your workload on SQL Database, sign up for SQL Database Index Advisor to automatically receive index recommendations.

- In some cases, you might enforce statistic recompilation if you see that the difference between the estimated and the actual number of rows in the execution plan is significant.
- Rewrite problematic queries, for example, to take advantage of query parameterization or to implement more optimal logic.

> **Tip**
> In Azure SQL Database, consider the [Query Store hints](<../query_store_hints/_index.md>) feature for forcing query hints on queries without code changes. For more information and examples, see [Query Store hints](<../query_store_hints/_index.md>).

<a id="Verify"></a>
