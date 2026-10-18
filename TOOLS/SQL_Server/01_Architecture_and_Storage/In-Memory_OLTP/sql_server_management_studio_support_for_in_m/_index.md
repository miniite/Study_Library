---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sql_server_management_studio_support_for_in_m"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server Management Studio Support for In-Memory OLTP

**Learn page, split into 2 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Use SQL Server Management Studio to manage memory-optimized tables, indexes on tables, natively compiled stored procedures, and user-defined table types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  SQL Server Management Studio is an integrated environment for managing your SQL Server infrastructure. SQL Server Management Studio provides tools to configure, monitor, and administer instances of SQL Server. For more information, see [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms)  
  
 The tasks in this topic describe how to use SQL Server Management Studio to manage memory-optimized tables; indexes on memory-optimized tables; natively compiled stored procedures; and user-defined, memory-optimized table types.  
  
 For information on how to programmatically create memory-optimized tables, see [Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure](<../creating_a_memory_optimized_table_and_a_nativ/_index.md>).  
  
### To create a database with a memory-optimized data filegroup  
  
1.  In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.  
  
2.  Right-click **Databases**, and then click **New Database**.  
  
3.  To add a new memory-optimized data filegroup, click the **Filegroups** page. Under **MEMORY OPTIMIZED DATA**, click **Add filegroup** and then enter the name of the memory-optimized data filegroup.  The column labeled **FILESTREAM Files** represents the number of containers in the filegroup. Containers are added on the **General** page.  
  
4.  To add a file (container) to the filegroup, click the **General** page. Under **Database files**, click **Add**. Select **File Type** as **FILESTREAM Data**, specify the logical name of the container, select the memory-optimized filegroup, and make sure that **Autogrowth / Maxsize** is set to **Unlimited**.  

     For more information on how to create a new database by using SQL Server Management Studio, see [Create a Database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/create-a-database).  
  
### To create a memory-optimized table  
  
1.  In **Object Explorer**, right-click the **Tables** node of your database, click **New**, and then click **Memory Optimized Table**.  
  
     A template for creating memory-optimized tables is displayed.  
  
2.  To replace the template parameters, click **Specify Values for Template Parameters** on the **Query** menu.  
  
     For more information on how to use templates, see [Template Explorer](https://learn.microsoft.com/en-us/ssms/template/template-explorer).  
  
3.  In **Object Explorer**, tables will be ordered first by disk-based tables followed by memory-optimized tables. Use **Object Explorer Details** to see all tables ordered by name.  
  
### To create a natively compiled stored procedure  
  
1.  In **Object Explorer**, right-click the **Stored Procedures** node of your database, click **New**, and then click **Natively Compiled Stored Procedure**.  
  
     A template for creating natively compiled stored procedures is displayed.  
  
2.  To replace the template parameters, click **Specify Values for Template Parameters** on the **Query menu**.  
  
     For more information on how to create a new stored procedure, see [Create a Stored Procedure](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/create-a-stored-procedure).  
  
### To create a user-defined memory-optimized table type  
  
1.  In **Object Explorer**, expand the **Types** node of your database, right-click the **User-Defined Table Types** node, click **New**, and then click **User-Defined Memory Optimized Table Type**.  
  
     A template for creating user-defined memory-optimized table type is displayed.  
  
2.  To replace the template parameters, click **Specify Values for Template Parameters** on the **Query** menu.  
  
     For more information on how to create a new stored procedure, see [CREATE TYPE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-type-transact-sql).

## Sections (read in order)

1. [Memory Monitoring](<01_Memory_Monitoring.md>)
2. [Supported Features in SQL Server Management Studio](<02_Supported_Features_in_SQL_Server_M.md>)
