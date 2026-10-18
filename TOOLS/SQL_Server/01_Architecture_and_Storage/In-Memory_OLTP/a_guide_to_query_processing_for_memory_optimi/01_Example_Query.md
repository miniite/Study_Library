---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/a_guide_to_query_processing_for_memory_optimi/01_Example_Query"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# A Guide to Query Processing for Memory-Optimized Tables - Example Query

[← overview](<_index.md>) · [SQL Server Query Processing for Disk-Based Tables →](<02_SQL_Server_Query_Processing_for_Di.md>) · section 1/5 of [A Guide to Query Processing for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about query processing for both memory-optimized tables and natively compiled stored procedures in In-Memory OLTP in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example will be used to illustrate the query processing concepts discussed in this article.  
  
 We consider two tables, Customer and Order. The following Transact-SQL script contains the definitions for these two tables and associated indexes, in their (traditional) disk-based form:  
  
```sql  
CREATE TABLE dbo.[Customer] (  
  CustomerID nchar (5) NOT NULL PRIMARY KEY,  
  ContactName nvarchar (30) NOT NULL   
)  
GO  
  
CREATE TABLE dbo.[Order] (  
  OrderID int NOT NULL PRIMARY KEY,  
  CustomerID nchar (5) NOT NULL,  
  OrderDate date NOT NULL  
)  
GO  
CREATE INDEX IX_CustomerID ON dbo.[Order](CustomerID)  
GO  
CREATE INDEX IX_OrderDate ON dbo.[Order](OrderDate)  
GO  
```  
  
 For constructing the query plans shown in this article, the two tables were populated with sample data from the Northwind sample database, which you can download from [Northwind and pubs Sample Databases for SQL Server 2000](https://github.com/Microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs).  
  
 Consider the following query, which joins the tables Customer and Order and returns the ID of the order and the associated customer information:  
  
```sql  
SELECT o.OrderID, c.* FROM dbo.[Customer] c INNER JOIN dbo.[Order] o ON c.CustomerID = o.CustomerID  
```  
  
 The estimated execution plan as displayed by SQL Server Management Studio is as follows  
  
 ![Query plan for join of disk-based tables.](<../../../_media/hekaton_query_plan_1_4617b4.png>)  
Query plan for join of disk-based tables.  
  
 About this query plan:  
  
-   The rows from the Customer table are retrieved from the clustered index, which is the primary data structure and has the full table data.  
  
-   Data from the Order table is retrieved using the nonclustered index on the CustomerID column. This index contains both the CustomerID column, which is used for the join, and the primary key column OrderID, which is returned to the user. Returning additional columns from the Order table would require lookups in the clustered index for the Order table.  
  
-   The logical operator **Inner Join** is implemented by the physical operator **Merge Join**. The other physical join types are **Nested Loops** and **Hash Join**. The **Merge Join** operator takes advantage of the fact that both indexes are sorted on the join column CustomerID.  
  
 Consider a slight variation on this query, which returns all columns from the Order table, not only OrderID column:  
  
```sql  
SELECT o.*, c.* FROM dbo.[Customer] c INNER JOIN dbo.[Order] o ON c.CustomerID = o.CustomerID  
```  
  
 The estimated plan for this query is:  
  
 ![Query plan for a hash join of disk-based tables.](<../../../_media/hekaton_query_plan_2_ab1a8b.png>)  
Query plan for a hash join of disk-based tables.  
  
 In this query, rows from the Order table are retrieved using the clustered index. The **Hash Match** physical operator is now used for the **Inner Join**. The clustered index on Order is not sorted on CustomerID, and so a **Merge Join** would require a sort operator, which would affect performance. Note the relative cost of the **Hash Match** operator (75%) compared with the cost of the **Merge Join** operator in the previous example (46%). The optimizer would have considered the **Hash Match** operator also in the previous example, but concluded that the **Merge Join** operator gave better performance.
