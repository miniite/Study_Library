---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/a_guide_to_query_processing_for_memory_optimi/03_Interpreted_Transact_SQL_Access_to"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# A Guide to Query Processing for Memory-Optimized Tables - Interpreted Transact-SQL Access to Memory-Optimized Tables

[← SQL Server Query Processing for Disk-Based Tables](<02_SQL_Server_Query_Processing_for_Di.md>) · [Natively Compiled Stored Procedures →](<04_Natively_Compiled_Stored_Procedure.md>) · section 3/5 of [A Guide to Query Processing for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about query processing for both memory-optimized tables and natively compiled stored procedures in In-Memory OLTP in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transact-SQL ad hoc batches and stored procedures are also referred to as interpreted Transact-SQL. Interpreted refers to the fact that the query plan is interpreted by the query execution engine for each operator in the query plan. The execution engine reads the operator and its parameters and performs the operation.  
  
 Interpreted Transact-SQL can be used to access both memory-optimized and disk-based tables. The following figure illustrates query processing for interpreted Transact-SQL access to memory-optimized tables:  
  
 ![Query processing pipeline for interpreted tsql.](<../../../_media/hekaton_query_plan_4_f99bb8.png>)  
Query processing pipeline for interpreted Transact-SQL access to memory-optimized tables.  
  
 As illustrated by the figure, the query processing pipeline remains mostly unchanged:  
  
-   The parser and algebrizer construct the query tree.  
  
-   The optimizer creates the execution plan.  
  
-   The query execution engine interprets the execution plan.  
  
 The main difference with the traditional query processing pipeline (figure 2) is that rows for memory-optimized tables are not retrieved from the buffer pool using Access Methods. Instead, rows are retrieved from the in-memory data structures through the In-Memory OLTP engine. Differences in data structures cause the optimizer to pick different plans in some cases, as illustrated by the following example.  
  
 The following Transact-SQL script contains memory-optimized versions of the Order and Customer tables, using hash indexes:  
  
```sql  
CREATE TABLE dbo.[Customer] (  
  CustomerID nchar (5) NOT NULL PRIMARY KEY NONCLUSTERED,  
  ContactName nvarchar (30) NOT NULL   
) WITH (MEMORY_OPTIMIZED=ON)  
GO  
  
CREATE TABLE dbo.[Order] (  
  OrderID int NOT NULL PRIMARY KEY NONCLUSTERED,  
  CustomerID nchar (5) NOT NULL INDEX IX_CustomerID HASH(CustomerID) WITH (BUCKET_COUNT=100000),  
  OrderDate date NOT NULL INDEX IX_OrderDate HASH(OrderDate) WITH (BUCKET_COUNT=100000)  
) WITH (MEMORY_OPTIMIZED=ON)  
GO  
```  
  
 Consider the same query executed on memory-optimized tables:  
  
```sql  
SELECT o.OrderID, c.* FROM dbo.[Customer] c INNER JOIN dbo.[Order] o ON c.CustomerID = o.CustomerID  
```  
  
 The estimated plan is as follows:  
  
 ![Query plan for join of memory optimized tables.](<../../../_media/hekaton_query_plan_5_2f49fe.png>)  
Query plan for join of memory-optimized tables.  
  
 Observe the following differences with the plan for the same query on disk-based tables (figure 1):  
  
-   This plan contains a table scan rather than a clustered index scan for the table Customer:  
  
    -   The definition of the table does not contain a clustered index.  
  
    -   Clustered indexes are not supported with memory-optimized tables. Instead, every memory-optimized table must have at least one nonclustered index and all indexes on memory-optimized tables can efficiently access all columns in the table without having to store them in the index or refer to a clustered index.  
  
-   This plan contains a **Hash Match** rather than a **Merge Join**. The indexes on both the Order and the Customer table are hash indexes, and are thus not ordered. A **Merge Join** would require sort operators that would decrease performance.
