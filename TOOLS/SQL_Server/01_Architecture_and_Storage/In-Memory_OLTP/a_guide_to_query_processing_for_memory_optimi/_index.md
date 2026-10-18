---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/a_guide_to_query_processing_for_memory_optimi"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# A Guide to Query Processing for Memory-Optimized Tables

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about query processing for both memory-optimized tables and natively compiled stored procedures in In-Memory OLTP in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/a-guide-to-query-processing-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  In-Memory OLTP introduces memory-optimized tables and natively compiled stored procedures in SQL Server. This article gives an overview of query processing for both memory-optimized tables and natively compiled stored procedures.  
  
 The document explains how queries on memory-optimized tables are compiled and executed, including:  
  
-   The query processing pipeline in SQL Server for disk-based tables.  
  
-   Query optimization; the role of statistics on memory-optimized tables as well as guidelines for troubleshooting bad query plans.  
  
-   The use of interpreted Transact-SQL to access memory-optimized tables.  
  
-   Considerations about query optimization for memory-optimized table access.  
  
-   Natively compiled stored procedure compilation and processing.  
  
-   Statistics that are used for cost estimation by the optimizer.  
  
-   Ways to fix bad query plans.

## Sections (read in order)

1. [Example Query](<01_Example_Query.md>)
2. [SQL Server Query Processing for Disk-Based Tables](<02_SQL_Server_Query_Processing_for_Di.md>)
3. [Interpreted Transact-SQL Access to Memory-Optimized Tables](<03_Interpreted_Transact_SQL_Access_to.md>)
4. [Natively Compiled Stored Procedures](<04_Natively_Compiled_Stored_Procedure.md>)
5. [Column Statistics and Joins](<05_Column_Statistics_and_Joins.md>)
