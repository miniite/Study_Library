---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/a_guide_to_query_processing_for_memory_optimi/04_Natively_Compiled_Stored_Procedure"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# A Guide to Query Processing for Memory-Optimized Tables - Natively Compiled Stored Procedures

[← Interpreted Transact-SQL Access to Memory-Optimized Tables](<03_Interpreted_Transact_SQL_Access_to.md>) · [Column Statistics and Joins →](<05_Column_Statistics_and_Joins.md>) · section 4/5 of [A Guide to Query Processing for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about query processing for both memory-optimized tables and natively compiled stored procedures in In-Memory OLTP in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Natively compiled stored procedures are Transact-SQL stored procedures compiled to machine code, rather than interpreted by the query execution engine. The following script creates a natively compiled stored procedure that runs the example query (from the Example Query section).  
  
```sql  
CREATE PROCEDURE usp_SampleJoin  
WITH NATIVE_COMPILATION, SCHEMABINDING, EXECUTE AS OWNER  
AS BEGIN ATOMIC WITH   
(  TRANSACTION ISOLATION LEVEL = SNAPSHOT,  
  LANGUAGE = 'english')  
  
  SELECT o.OrderID, c.CustomerID, c.ContactName   
FROM dbo.[Order] o INNER JOIN dbo.[Customer] c   
  ON c.CustomerID = o.CustomerID  
  
END  
```  
  
 Natively compiled stored procedures are compiled at create time, whereas interpreted stored procedures are compiled at first execution time. (A portion of the compilation, particularly parsing and algebrization, take place at create. However, for interpreted stored procedures, optimization of the query plans takes place at first execution.) The recompilation logic is similar. Natively compiled stored procedures are recompiled on first execution of the procedure if the server is restarted. Interpreted stored procedures are recompiled if the plan is no longer in the plan cache. The following table summarizes compilation and recompilation cases for both natively compiled and interpreted stored procedures:  
  
|Compilation type|Natively compiled|Interpreted|  
|-|-----------------------|-----------------|  
|Initial compilation|At create time.|At first execution.|  
|Automatic recompilation|Upon first execution of the procedure after a database or server restart.|On server restart. Or, eviction from the plan cache, usually based on schema or stats changes, or memory pressure.|  
|Manual recompilation|Use **sp_recompile**.|Use **sp_recompile**. You can manually evict the plan from the cache, for example through DBCC FREEPROCCACHE. You can also create the stored procedure WITH RECOMPILE and the stored procedure will be recompiled at every execution.|  
  
### Compilation and Query Processing  
 The following diagram illustrates the compilation process for natively compiled stored procedures:  
  
 ![Native compilation of stored procedures.](<../../../_media/hekaton_query_plan_6_499bc9.png>)  
Native compilation of stored procedures.  
  
 The process is described as,  
  
1.  The user issues a **CREATE PROCEDURE** statement to SQL Server.  
  
2.  The parser and algebrizer create the processing flow for the procedure, as well as query trees for the Transact-SQL queries in the stored procedure.  
  
3.  The optimizer creates optimized query execution plans for all the queries in the stored procedure.  
  
4.  The In-Memory OLTP compiler takes the processing flow with the embedded optimized query plans and generates a DLL that contains the machine code for executing the stored procedure.  
  
5.  The generated DLL is loaded into memory.  
  
 Invocation of a natively compiled stored procedure translates to calling a function in the DLL.  
  
 ![Execution of natively compiled stored procedures.](<../../../_media/hekaton_query_plan_7_24ee7c.png>)  
Execution of natively compiled stored procedures.  
  
 Invocation of a natively compiled stored procedure is described as follows:  
  
1.  The user issues an **EXEC** _usp_myproc_ statement.  
  
2.  The parser extracts the name and stored procedure parameters.  
  
     If the statement was prepared, for example using **sp_prep_exec**, the parser does not need to extract the procedure name and parameters at execution time.  
  
3.  The In-Memory OLTP runtime locates the DLL entry point for the stored procedure.  
  
4.  The machine code in the DLL is executed and the results of are returned to the client.  
  
 **Parameter sniffing**  
  
 Interpreted Transact-SQL stored procedures are compiled at first execution, in contrast to natively compiled stored procedures, which are compiled at create time. When interpreted stored procedures are compiled at invocation, the values of the parameters supplied for this invocation are used by the optimizer when generating the execution plan. This use of parameters during compilation is called parameter sniffing.  
  
 Parameter sniffing is not used for compiling natively compiled stored procedures. All parameters to the stored procedure are considered to have UNKNOWN values. Like interpreted stored procedures, natively compiled stored procedures also support the **OPTIMIZE FOR** hint. For more information, see [Query Hints &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).  
  
### Retrieving a Query Execution Plan for Natively Compiled Stored Procedures  
 The query execution plan for a natively compiled stored procedure can be retrieved using **Estimated Execution Plan** in Management Studio, or using the SHOWPLAN_XML option in Transact-SQL. For example:  
  
```sql  
SET SHOWPLAN_XML ON  
GO  
EXEC dbo.usp_myproc  
GO  
SET SHOWPLAN_XML OFF  
GO  
```  
  
 The execution plan generated by the query optimizer consists of a tree with query operators on the nodes and leaves of the tree. The structure of the tree determines the interaction (the flow of rows from one operator to another) between the operators. In the graphical view of SQL Server Management Studio, the flow is from right to left. For example, the query plan in figure 1 contains two index scan operators, which supplies rows to a merge join operator. The merge join operator supplies rows to a select operator. The select operator, finally, returns the rows to the client.  
  
### Query Operators in Natively Compiled Stored Procedures  
 The following table summarizes the query operators supported inside natively compiled stored procedures:  
  
|Operator|Sample query|Notes|  
|--------------|------------------|-----------|  
|SELECT|`SELECT OrderID FROM dbo.[Order]`||  
|INSERT|`INSERT dbo.Customer VALUES ('abc', 'def')`||  
|UPDATE|`UPDATE dbo.Customer SET ContactName='ghi' WHERE CustomerID='abc'`||  
|DELETE|`DELETE dbo.Customer WHERE CustomerID='abc'`||  
|Compute Scalar|`SELECT OrderID+1 FROM dbo.[Order]`|This operator is used both for intrinsic functions and type conversions. Not all functions and type conversions are supported inside natively compiled stored procedures.|  
|Nested Loops Join|`SELECT o.OrderID, c.CustomerID FROM dbo.[Order] o INNER JOIN dbo.[Customer] c`|Nested Loops is the only join operator supported in natively compiled stored procedures. All plans that contain joins will use the Nested Loops operator, even if the plan for same query executed as interpreted Transact-SQL contains a hash or merge join.|  
|Sort|`SELECT ContactName FROM dbo.Customer ORDER BY ContactName`||  
|Top|`SELECT TOP 10 ContactName FROM dbo.Customer`||  
|Top-sort|`SELECT TOP 10 ContactName FROM dbo.Customer  ORDER BY ContactName`|The **TOP** expression (the number of rows to be returned) cannot exceed 8,000 rows. Fewer if there are also join and aggregation operators in the query. Joins and aggregation do typically reduce the number of rows to be sorted, compared with the row count of the base tables.|  
|Stream Aggregate|`SELECT count(CustomerID) FROM dbo.Customer`|Note that the Hash Match operator is not supported for aggregation. Therefore, all aggregation in natively compiled stored procedures uses the Stream Aggregate operator, even if the plan for the same query in interpreted Transact-SQL uses the Hash Match operator.|
