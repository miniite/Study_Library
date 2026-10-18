---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_usage_scenarios/05_Identify_and_improve_ad_hoc_worklo"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store Usage Scenarios - Identify and improve ad hoc workloads

[← Keep performance stability during upgrade](<04_Keep_performance_stability_during.md>) · [overview ↑](<_index.md>) · section 5/5 of [Query Store Usage Scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how Query Store can be used to track and ensure predictable workload performance. Consider several examples in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some workloads don't have dominant queries that you can tune to improve overall application performance. Those workloads are typically characterized with relatively large number of different queries each of them consuming portion of system resources. Being unique, those queries are executed very rarely (usually only once, thus name ad hoc), so their runtime consumption is not critical. On the other hand, given that application is generating net new queries all the time, significant portion of system resources is spent on query compilation, which isn't optimal. This isn't ideal situation for Query Store either given that large number of queries and plans flood the space you have reserved which means that Query Store will likely end up in the read-only mode very quickly. If you activated **Size Based Cleanup Policy** ([highly recommended](<../best_practice_with_the_query_store/_index.md>) to keep Query Store always up and running), then background process will be cleaning Query Store structures most of the time also taking significant system resources.  
  
 The **Top Resource Consuming Queries** view gives you a first indication of the ad hoc nature of your workload:  
  
![Screenshot of the Top Resource Consuming Queries view showing that the majority of top resources consuming queries is only executed once.](<../../../_media/query_store_usage_6_cf5f1c.png>)  
  
Use **Execution Count** metric to analyze whether your top queries are ad hoc (this requires you to run Query Store with `QUERY_CAPTURE_MODE = ALL`). From the diagram above, you can see that 90% of your **Top Resource Consuming Queries** are executed only once.  
  
Alternatively, you can run Transact-SQL script to get total number of query texts, queries, and plans in the system and determine how different they are by comparing the `query_hash` and `query_plan_hash`:  
  
```sql  
--Do cardinality analysis when suspect on ad hoc workloads
SELECT COUNT(*) AS CountQueryTextRows FROM sys.query_store_query_text;  
SELECT COUNT(*) AS CountQueryRows FROM sys.query_store_query;  
SELECT COUNT(DISTINCT query_hash) AS CountDifferentQueryRows FROM  sys.query_store_query;  
SELECT COUNT(*) AS CountPlanRows FROM sys.query_store_plan;  
SELECT COUNT(DISTINCT query_plan_hash) AS  CountDifferentPlanRows FROM  sys.query_store_plan;  
```  
  
This is one potential result you can get in case of workload with ad hoc queries:  
  
![Screenshot of the potential result you can get in case of workload with ad hoc queries.](<../../../_media/query_store_usage_7_437830.png>)  
  
Query result shows that despite the large number of queries and plans in the Query Store their `query_hash` and `query_plan_hash` are actually not different. A ratio between unique query texts and unique query hashes, which is much bigger than 1, is an indication that workload is a good candidate for parameterization, as the only difference between the queries is literal constant (parameter) provided as part of the query text.  
  
Usually, this situation happens if your application generates queries (instead of invoking stored procedures or parameterized queries) or if it relies on object-relational mapping frameworks that generate queries by default.  
  
If you are in control of the application code, you may consider rewriting of the data access layer to utilize stored procedures or parameterized queries. However, this situation can be also significantly improved without application changes by forcing query parameterization for the entire database (all queries) or for the individual query templates with the same `query_hash`.  
  
Approach with individual query templates requires plan guide creation:  
  
```sql  
--Apply plan guide for the selected query template 
DECLARE @stmt nvarchar(max);  
DECLARE @params nvarchar(max);  
EXEC sp_get_query_template   
    N'<your query text goes here>',  
    @stmt OUTPUT,   
    @params OUTPUT;  
  
EXEC sp_create_plan_guide   
    N'TemplateGuide1',   
    @stmt,   
    N'TEMPLATE',   
    NULL,   
    @params,   
    N'OPTION (PARAMETERIZATION FORCED)';  
```  
  
Solution with plan guides is more precise but it requires more work.  
  
If all your queries (or the majority of them) are candidates for auto-parameterization, consider configuring `PARAMETERIZATION = FORCED` for the entire database. For more information, see [Guidelines for Using Forced Parameterization](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).
  
```sql  
--Apply forced parameterization for entire database  
ALTER DATABASE <database name> SET PARAMETERIZATION FORCED;  
```  

After you apply any of these steps, **Top Resource Consuming Queries** will show you different picture of your workload.  
  
![Screenshot of the Top Resource Consuming Queries view showing a different picture of your workload.](<../../../_media/query_store_usage_8_8d0bb4.png>)  
  
In some cases, your application may generate lots of different queries which are not good candidates for auto-parameterization. In that case, you see large number of queries in the system but the ratio between unique queries and unique `query_hash` is likely close to 1.  
  
In that case, you may want to enable the [**Optimize for Ad hoc Workloads**](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/optimize-for-ad-hoc-workloads-server-configuration-option) server option to prevent wasting cache memory on queries that won't likely be executed again. To prevent capture of those queries in the Query Store, set `QUERY_CAPTURE_MODE` to `AUTO`.  
  
```sql  
EXEC sys.sp_configure N'show advanced options', N'1' RECONFIGURE WITH OVERRIDE
GO
EXEC sys.sp_configure N'optimize for ad hoc workloads', N'1'
GO
RECONFIGURE WITH OVERRIDE
GO 
  
ALTER DATABASE [QueryStoreTest] SET QUERY_STORE CLEAR;  
ALTER DATABASE [QueryStoreTest] SET QUERY_STORE = ON   
    (OPERATION_MODE = READ_WRITE, QUERY_CAPTURE_MODE = AUTO);  
```

## Related content

- [Monitor performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>)
- [Best practices for monitoring workloads with Query Store](<../best_practice_with_the_query_store/_index.md>)
- [Upgrade databases using the Query Tuning Assistant](<../../Tuning_Methodology/upgrade_dbcompat_using_qta/_index.md>)
