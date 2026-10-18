---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/database_engine_tuning_advisor/01_Database_Engine_Tuning_Advisor_ben"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database Engine Tuning Advisor - Database Engine Tuning Advisor benefits

[← overview](<_index.md>) · [DTA Components and Concepts →](<02_DTA_Components_and_Concepts.md>) · section 1/5 of [Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use Database Engine Tuning Advisor to troubleshoot, tune a large set of queries, analyze design changes, and manage storage space in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Optimizing query performance can be difficult without a full understanding the database structure and the queries that are run against the database. The **Database Engine Tuning Advisor (DTA)** can make this task easier by analyzing the current query plan cache or by analyzing a workload of Transact-SQL queries that you create and recommending an appropriate physical design. For more advanced database administrators, DTA exposes a powerful mechanism to perform exploratory what-if analysis of different physical design alternatives. The DTA can provide the following information.  
  
-   Recommend the best mix of rowstore and [columnstore](<../columnstore_index_recommendations_in_database.md>) indexes for databases by using the query optimizer to analyze queries in a workload.  
  
-   Recommend aligned or non-aligned partitions for databases referenced in a workload.  
  
-   Recommend indexed views for databases referenced in a workload.  
  
-   Analyze the effects of the proposed changes, including index usage, query distribution among tables, and query performance in the workload.  
  
-   Recommend ways to tune the database for a small set of problem queries.  
  
-   Allow you to customize the recommendation by specifying advanced options such as disk space constraints.  
  
-   Provide reports that summarize the effects of implementing the recommendations for a given workload.  

-   Consider alternatives in which you supply possible design choices in the form of hypothetical configurations for Database Engine Tuning Advisor to evaluate.

-   Tune workloads from a variety of sources including SQL Server Query Store, Plan Cache, SQL Server Profiler Trace file or table, or a .SQL file.

  
The Database Engine Tuning Advisor is designed to handle the following types of query workloads:  
  
-   Online transaction processing (OLTP) queries only  
  
-   Online analytical processing (OLAP) queries only  
  
-   Mixed OLTP and OLAP queries  
  
-   Query-heavy workloads (more queries than data modifications)  
  
-   Update-heavy workloads (more data modifications than queries)
