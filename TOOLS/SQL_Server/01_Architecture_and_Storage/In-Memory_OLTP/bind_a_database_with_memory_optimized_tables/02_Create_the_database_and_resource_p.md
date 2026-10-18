---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/bind_a_database_with_memory_optimized_tables/02_Create_the_database_and_resource_p"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bind a Database with Memory-Optimized Tables to a Resource Pool - Create the database and resource pool

[← Steps to bind a database to a resource pool](<01_Steps_to_bind_a_database_to_a_reso.md>) · [Change MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on an existing pool →](<03_Change_MIN_MEMORY_PERCENT_and_MAX.md>) · section 2/5 of [Bind a Database with Memory-Optimized Tables to a Resource Pool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create a separate resource pool to manage memory consumption for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create the database and resource pool in any order. What matters is that they both exist prior to binding the database to the resource pool.  
  
###  <a name="bkmk_CreateDatabase"></a> Create the database  
 The following Transact-SQL creates a database named IMOLTP_DB which will contain one or more memory-optimized tables. The path \<driveAndPath> must exist prior to running this command.  
  
```sql  
CREATE DATABASE IMOLTP_DB  
GO  
ALTER DATABASE IMOLTP_DB ADD FILEGROUP IMOLTP_DB_fg CONTAINS MEMORY_OPTIMIZED_DATA  
ALTER DATABASE IMOLTP_DB ADD FILE( NAME = 'IMOLTP_DB_fg' , FILENAME = 'c:\data\IMOLTP_DB_fg') TO FILEGROUP IMOLTP_DB_fg;  
GO  
```  
  
###  <a name="bkmk_DeterminePercent"></a> Determine the minimum value for MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT  
 Once you determine the memory needs for your memory-optimized tables, you need to determine what percentage of available memory you need, and set the memory percentages to that value or higher.  
  
 **Example:**   
For this example we will assume that from your calculations you determined that your memory-optimized tables and indexes need 16 GB of memory. Assume that you have 32 GB of memory committed for your use.  
  
 At first glance it could seem that you need to set MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT to 50 (16 is 50% of 32).  However, that would not give your memory-optimized tables sufficient memory. Looking at the table below ([Percent of memory available for memory-optimized tables and indexes](<_index.md>)) we see that if there is 32 GB of committed memory, only 80% of that is available for memory-optimized tables and indexes.  Therefore, we calculate the min and max percentages based upon the available memory, not the committed memory.  
  
 `memoryNeeded = 16`   
 `memoryCommitted = 32`   
 `availablePercent = 0.8`   
 `memoryAvailable = memoryCommitted * availablePercent`   
 `percentNeeded = memoryNeeded / memoryAvailable`  
  
 Plugging in real numbers:   
`percentNeeded = 16 / (32 * 0.8) = 16 / 25.6 = 0.625`  
  
 Thus you need at least 62.5% of the available memory to meet the 16 GB requirement of your memory-optimized tables and indexes.  Since the values for MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT must be integers, we set them to at least 63%.  
  
###  <a name="bkmk_CreateResourcePool"></a> Create a resource pool and configure memory  
 When configuring memory for memory-optimized tables, the capacity planning should be done based on MIN_MEMORY_PERCENT, not on MAX_MEMORY_PERCENT.  See [ALTER RESOURCE POOL &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-pool-transact-sql) for information on MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT. This provides more predictable memory availability for memory-optimized tables as MIN_MEMORY_PERCENT causes memory pressure to other resource pools to make sure it is honored. To ensure that memory is available and help avoid out-of-memory conditions, the values for MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT should be the same. See [Percent of memory available for memory-optimized tables and indexes](<_index.md>) below for the percent of memory available for memory-optimized tables based on the amount of committed memory.  
  
 See [Best Practices: Using In-Memory OLTP in a VM environment](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2016/dn529286(v=sql.130)) for more information when working in a VM environment.  
  
 The following Transact-SQL code creates a resource pool named Pool_IMOLTP with half of the memory available for its use.  After the pool is created Resource Governor is reconfigured to include Pool_IMOLTP.  
  
```sql  
-- set MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT to the same value  
CREATE RESOURCE POOL Pool_IMOLTP   
  WITH   
    ( MIN_MEMORY_PERCENT = 63,   
    MAX_MEMORY_PERCENT = 63 );  
GO  
  
ALTER RESOURCE GOVERNOR RECONFIGURE;  
GO  
```

## Bind the database to the pool

Use the system function `sp_xtp_bind_db_resource_pool` to bind the database to the resource pool. The function takes two parameters: the database name and the resource pool name.  
  
 The following Transact-SQL defines a binding of the database IMOLTP_DB to the resource pool Pool_IMOLTP. The binding does not become effective until you bring the database online.  
  
```sql  
EXEC sp_xtp_bind_db_resource_pool 'IMOLTP_DB', 'Pool_IMOLTP'  
GO  
```  
  
 The system function sp_xtp_bind_db_resource_pool takes two string parameters: database_name and pool_name.

## Confirm the binding

Confirm the binding, noting the resource pool id for IMOLTP_DB. It should not be NULL.  
  
```sql  
SELECT d.database_id, d.name, d.resource_pool_id  
FROM sys.databases d  
GO  
```

## Make the binding effective

You must take the database offline and back online after binding it to the resource pool for binding to take effect. If your database was bound to an a different pool earlier, this removes the allocated memory from the previous resource pool and memory allocations for your memory-optimized table and indexes will now come from the resource pool newly bound with the database.  
  
```sql  
USE master  
GO  
  
ALTER DATABASE IMOLTP_DB SET OFFLINE  
GO  
ALTER DATABASE IMOLTP_DB SET ONLINE  
GO  
  
USE IMOLTP_DB  
GO  
```  
  
 And now, the database is bound to the resource pool.
