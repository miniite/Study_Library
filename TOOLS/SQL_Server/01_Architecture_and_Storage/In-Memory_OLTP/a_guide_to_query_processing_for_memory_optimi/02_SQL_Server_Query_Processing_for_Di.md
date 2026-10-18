---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/a_guide_to_query_processing_for_memory_optimi/02_SQL_Server_Query_Processing_for_Di"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# A Guide to Query Processing for Memory-Optimized Tables - SQL Server Query Processing for Disk-Based Tables

[← Example Query](<01_Example_Query.md>) · [Interpreted Transact-SQL Access to Memory-Optimized Tables →](<03_Interpreted_Transact_SQL_Access_to.md>) · section 2/5 of [A Guide to Query Processing for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about query processing for both memory-optimized tables and natively compiled stored procedures in In-Memory OLTP in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following diagram outlines the query processing flow in SQL Server for ad hoc queries:  
  
 ![SQL Server query processing pipeline.](<../../../_media/hekaton_query_plan_3_5b72d4.png>)  
SQL Server query processing pipeline.  
  
 In this scenario:  
  
1.  The user issues a query.  
  
2.  The parser and algebrizer construct a query tree with logical operators based on the Transact-SQL text submitted by the user.  
  
3.  The optimizer creates an optimized query plan containing physical operators (for example, nested-loops join). After optimization, the plan may be stored in the plan cache. This step is bypassed if the plan cache already contains a plan for this query.  
  
4.  The query execution engine processes an interpretation of the query plan.  
  
5.  For each index seek, index scan, and table scan operator, the execution engine requests rows from the respective index and table structures from Access Methods.  
  
6.  Access Methods retrieves the rows from the index and data pages in the buffer pool and loads pages from disk into the buffer pool as needed.  

 For the first example query, the execution engine requests rows in the clustered index on Customer and the nonclustered index on Order from Access Methods. Access Methods traverses the B-tree index structures to retrieve the requested rows. In this case all rows are retrieved as the plan calls for full index scans.  

> **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>).
