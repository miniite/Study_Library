---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sql_server_management_studio_support_for_in_m/01_Memory_Monitoring"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server Management Studio Support for In-Memory OLTP - Memory Monitoring

[← overview](<_index.md>) · [Supported Features in SQL Server Management Studio →](<02_Supported_Features_in_SQL_Server_M.md>) · section 1/2 of [SQL Server Management Studio Support for In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Use SQL Server Management Studio to manage memory-optimized tables, indexes on tables, natively compiled stored procedures, and user-defined table types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-management-studio-support-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### View Memory Usage by Memory-Optimized Objects Report  
  
-   In **Object Explorer**, right-click your database, click **Reports**, click **Standard Reports**, and then click **Memory Usage By Memory Optimized Objects**.  
  
     This report provides detailed data on the utilization of memory space by memory-optimized objects within the database.  
  
#### View Properties for Allocated and Used Memory for a Table, Database  
  
1.  To get information about in-memory usage:  
  
    -   In **Object Explorer**, right-click on your memory-optimized table, click **Properties**, and then the **Storage** page. The value for the **Data Space** property indicates the memory used by the data in the table. The value for the **Index Space** property indicates the memory used by the indexes on table.  
  
    -   In **Object Explorer**, right-click on your database, click **Properties**, and then click the **General** page. The value for the **Memory Allocated To Memory Optimized Objects** property indicates the memory allocated to memory-optimized objects in the database. The value for the **Memory Used By Memory Optimized Objects** property indicates the memory used by memory-optimized objects in the database.
