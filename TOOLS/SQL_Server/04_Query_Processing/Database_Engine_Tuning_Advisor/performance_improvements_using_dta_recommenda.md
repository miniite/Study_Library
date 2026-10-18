---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/performance_improvements_using_dta_recommenda"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-improvements-using-dta-recommendations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance Improvements using Database Engine Tuning Advisor (DTA) recommendations

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-improvements-using-dta-recommendations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Database Engine Tuning Advisor can recommend a combination of rowstore and columnstore indexes by analyzing a database workload in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-improvements-using-dta-recommendations](https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-improvements-using-dta-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

---
The performance of data warehousing and analytic workloads can greatly benefit from **columnstore** indexes, particularly for queries that need to scan large tables. **Rowstore** (B+-tree) indexes are most effective for queries that access relatively small amounts of data searching for a particular value or range of values. Since rowstore indexes can deliver rows in sorted order, they can also reduce the cost of sorting in query execution plans. Therefore, the choice of which combination of rowstore and columnstore indexes to build is dependent on your application's workload.

The Database Engine Tuning Advisor (DTA), starting in SQL Server 2016, can recommend a suitable **combination of rowstore and columnstore** indexes by analyzing a given database workload. 

To demonstrate the benefits of DTA's recommendations on workload performance, we experimented with several real customer workloads. For each customer workload, we let DTA analyze individual queries as well as the full workload of queries. We consider three alternatives:
  
  1. **Columnstore only**: Build only columnstore indexes for all tables without using DTA. 
  2. **DTA (rowstore only)**: Run DTA with the option to recommend rowstore indexes only.
  3. **DTA (rowstore + columnstore)**: Run DTA with the option to recommend both rowstore and columnstore indexes.  
   
In each case, we then implemented the recommended indexes. We report the CPU Time (in milliseconds) averaged over multiple runs of the query or the workload. The figure below plots the CPU time in milliseconds for workloads across two different customer databases. Note that the y-axis (CPU Time) uses a logarithmic scale.   

![Screenshot of a bar graph showing DTA columnstore rowstore performance.](<../../_media/dta_columnstore_rowstore_performance_7ea197.gif>)

**Need for mixed physical designs**: The first set of bars corresponding to Customer 1 Query 1. DTA (rowstore + columnstore) recommends a set of four columnstore and six rowstore indexes which results in 2.5X - 4X lower CPU time compared to columnstore index only and DTA (rowstore only). This demonstrates the benefits of mixed physical designs consisting of rowstore and columnstore indexes *even for a single query*. 

**Effectiveness of rowstore index recommendations**: The second and third set of bars (corresponding to Customer 1 Query 2 and Customer 2 Query 1) are cases where the queries have selective filter predicates that benefit from suitable rowstore indexes. For both these queries, DTA (rowstore only) and DTA (rowstore + columnstore) recommends rowstore indexes only. These examples also show that even when DTA is invoked with the option to recommend columnstore indexes, its cost-based approach ensures that it recommends a columnstore index only if the workload can actually benefit from it.

**Effectiveness of columnstore index recommendations**: The fourth set of bars corresponding to Customer 2 Query 2 represents a case where the query scans large tables which would benefit from columnstore indexes. DTA (rowstore only) generates a recommendation whose CPU Time is higher compared to when columnstore indexes are present. DTA (rowstore + columnstore) recommends suitable columnstore indexes, thus matching the query execution performance of the columnstore only option.

**Effectiveness of recommendations for workload with multiple queries**: The final set of bars corresponding to the full workload for Customer 2 exemplifies DTA's ability to analyze multiple queries in the workload to recommend a suitable set of rowstore and columnstore indexes which can improve the overall workload's execution cost. DTA (rowstore + columnstore) recommends four columnstore indexes and tens of rowstore indexes that result in over an order of magnitude improvement for the workload when compared to the option that builds only columnstore indexes; and about 4X-5X improvement when compared to DTA (rowstore only).

In summary, the above examples illustrate DTA's ability to suitably use both rowstore and columnstore indexes supported in the SQL Server Database Engine, and recommend an appropriate combination of indexes that can significantly reduce CPU Time for the workload. 

See Also
---
[Database Engine Tuning Advisor](<database_engine_tuning_advisor/_index.md>)

[Columnstore index recommendations in Database Engine Tuning Advisor (DTA)](<columnstore_index_recommendations_in_database.md>)

[Columnstore Indexes Guide](<../../02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>)

[Columnstore Indexes for Data Warehousing](<../../02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_data_warehouse.md>)

[CREATE COLUMNSTORE INDEX (Transact-SQL)](<../../02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/_index.md>)

[CREATE INDEX (Transact-SQL)](<../../02_Indexing/Index_DDL_Reference/create_index_transact_sql/_index.md>)
