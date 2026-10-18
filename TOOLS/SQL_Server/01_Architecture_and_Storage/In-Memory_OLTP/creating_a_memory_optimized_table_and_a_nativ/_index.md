---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/creating_a_memory_optimized_table_and_a_nativ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure

**Learn page, split into 2 sections** · `sample` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure)

<!-- explainer:start -->
> **From Microsoft Learn** - This sample introduces you to the syntax for In-Memory OLTP to create a memory-optimized table and a natively compiled stored procedure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This topic contains a sample that introduces you to the syntax for In-Memory OLTP.  

To enable an application to use In-Memory OLTP, you need to complete the following tasks:  

-   Create a memory-optimized data filegroup and add a container to the filegroup.  
  
-   Create memory-optimized tables and indexes. For more information, see [CREATE TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql).  
  
-   Load data into the memory-optimized table and update statistics after loading the data and before creating the compiled stored procedures. For more information, see [Statistics for Memory-Optimized Tables](<../statistics_for_memory_optimized_tables.md>).  
  
-   Create natively compiled stored procedures to access data in memory-optimized tables. For more information, see [CREATE PROCEDURE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql). You can also use a traditional, interpreted Transact-SQL to access data in memory-optimized tables.  
  
-   As needed, migrate data from existing tables to memory-optimized tables.

## Sections (read in order)

1. [Background on In-Memory objects](<01_Background_on_In_Memory_objects.md>)
2. [Code example in T-SQL](<02_Code_example_in_T_SQL.md>)
