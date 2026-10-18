---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/bind_a_database_with_memory_optimized_tables/03_Change_MIN_MEMORY_PERCENT_and_MAX"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bind a Database with Memory-Optimized Tables to a Resource Pool - Change MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on an existing pool

[← Create the database and resource pool](<02_Create_the_database_and_resource_p.md>) · [Percent of memory available for memory-optimized tables and indexes →](<04_Percent_of_memory_available_for_me.md>) · section 3/5 of [Bind a Database with Memory-Optimized Tables to a Resource Pool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to create a separate resource pool to manage memory consumption for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you add additional memory to the server or the amount of memory needed for your memory-optimized tables changes, you may need to alter the value of MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT. The following steps show you how to alter the value of MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on a resource pool. See the section below, for guidance on what values to use for MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT.  See the topic [Best Practices: Using In-Memory OLTP in a VM environment](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2016/dn529286(v=sql.130)) for more information.  
  
1.  Use `ALTER RESOURCE POOL` to change the value of both MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT.  
  
2.  Use `ALTER RESOURCE GOVERNOR` to reconfigure the Resource Governor with the new values.  
  
 **Sample Code**  
  
```sql  
ALTER RESOURCE POOL Pool_IMOLTP  
WITH  
     ( MIN_MEMORY_PERCENT = 70,  
       MAX_MEMORY_PERCENT = 70 )   
GO  
  
-- reconfigure the Resource Governor  
ALTER RESOURCE GOVERNOR RECONFIGURE  
GO  
```
