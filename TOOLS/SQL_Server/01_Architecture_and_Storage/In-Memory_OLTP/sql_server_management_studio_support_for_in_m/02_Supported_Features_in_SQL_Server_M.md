---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sql_server_management_studio_support_for_in_m/02_Supported_Features_in_SQL_Server_M"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server Management Studio Support for In-Memory OLTP - Supported Features in SQL Server Management Studio

[← Memory Monitoring](<01_Memory_Monitoring.md>) · [overview ↑](<_index.md>) · section 2/2 of [SQL Server Management Studio Support for In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Use SQL Server Management Studio to manage memory-optimized tables, indexes on tables, natively compiled stored procedures, and user-defined table types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server Management Studio supports features and operations that are supported by the database engine on databases with memory-optimized data filegroup, memory-optimized tables, indexes, and natively compiled stored procedures.  
  
 For database, table, stored procedure, user-defined table type, or index objects, the following SQL Server Management Studio features have been updated or extended to support In-Memory OLTP.  
  
-   Object Explorer  
  
    -   Context menus  
  
    -   Filter settings  
  
    -   Script As  
  
    -   Tasks  
  
    -   Reports  
  
    -   Properties  
  
    -   Database tasks:  
  
        -   Attach and detach a database that contains memory-optimized tables.  
  
             The **Attach Databases** user interface does not display the memory-optimized data filegroup. However, you can proceed with attaching the database and the database will be attached correctly.  
  
            > **Note**
            >  If you want to use SQL Server Management Studio to attach a database that has a memory-optimized data filegroup container, and if the database's memory-optimized data filegroup container was created on another computer, the location of the memory-optimized data filegroup container must be the same on both computers. If you want the location of the database's memory-optimized data filegroup container to be different on the new computer, you can, use Transact-SQL to attach the database. In the following example, the location of the memory-optimized data filegroup container on the new computer is C:\Folder2. But when the memory-optimized data filegroup container was created, on the first computer, the location was C:\Folder1.  
            >   
            >  `CREATE DATABASE[imoltp] ON`  
            >   
            >  `(NAME =N'imoltp',FILENAME=N'C:\Folder2\imoltp.mdf'),`  
            >   
            >  `(NAME =N'imoltp_mod1',FILENAME=N'C:\Folder2\imoltp_mod1'),`  
            >   
            >  `(NAME =N'imoltp_log',FILENAME=N'C:\Folder2\imoltp_log.ldf')`  
            >   
            >  `FOR ATTACH`  
            >   
            >  `GO`  
  
        -   Generate scripts.  
  
             In the **Generate and Publish Scripts Wizard**, the default value for **Check for object existence** scripting option is FALSE. If the value of **Check for object existence** scripting option is set to TRUE in the **Set Scripting Options** screen of the wizard, the script generated would contain "CREATE PROCEDURE <procedure_name> AS" and "ALTER PROCEDURE <procedure_name> <procedure_definition>". When executed, the generated script will return an error as ALTER PROCEDURE is not supported on natively compiled stored procedures.  
  
             To change the generated script for each natively compiled stored procedure:  
  
            1.  In "CREATE PROCEDURE <procedure_name> AS", replace "AS" with "<procedure_definition>".  
  
            2.  Delete "ALTER PROCEDURE <procedure_name> <procedure_definition>".  
  
        -   Copy databases. For databases with memory-optimized objects, the creation of the database on the destination server and transfer of data will not be executed within a transaction.  
  
        -   Import and export data. Use the **SQL Server Import and Export WizardCopy data from one or more tables or views** option. If the destination table is a memory-optimized table that does not exist in the destination database:  
  
            1.  In the **SQL Server Import and Export Wizard**, in the **Specify Table Copy or Query** screen, select **Copy data from one or more tables or views**. Then click **Next**.  
  
            2.  Click **Edit Mappings**. Then select **Create destination table** and click **Edit SQL**. Enter the CREATE TABLE syntax for creating a memory-optimized table on the destination database. Click **OK** and complete the remaining steps in the wizard.  
  
        -   Maintenance plans. The maintenance tasks reorganize index and rebuild index are not supported on memory-optimized tables and their indexes. Therefore, when a maintenance plan for rebuild index and reorganize index are executed, the memory-optimized tables and their indexes in the selected databases are omitted.  
  
             The maintenance task update statistics are not supported with a sample scan on memory-optimized tables and their indexes. Therefore, when a maintenance plan for update statistics is executed, the statistics for memory-optimized tables and their indexes are always updated to **WITH FULLSCAN, NORECOMPUTE**.  
  
-   Object Explorer details pane  
  
-   Template Explorer

## Unsupported Features in SQL Server Management Studio

For In-Memory OLTP objects, SQL Server Management Studio does not support features and operations that are also not supported by the database engine.  
  
 For more information on unsupported SQL Server features, see [Unsupported SQL Server Features for In-Memory OLTP](<../unsupported_sql_server_features_for_in_memory.md>).

## Related content

- [Transact-SQL Support for In-Memory OLTP](<../transact_sql_support_for_in_memory_oltp.md>)
