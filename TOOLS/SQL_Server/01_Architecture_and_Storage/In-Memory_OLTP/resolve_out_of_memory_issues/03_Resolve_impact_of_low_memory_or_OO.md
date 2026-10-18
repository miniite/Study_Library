---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/resolve_out_of_memory_issues/03_Resolve_impact_of_low_memory_or_OO"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resolve Out Of Memory issues - Resolve impact of low memory or OOM conditions on the workload

[← Resolve database restore failures due to OOM](<02_Resolve_database_restore_failures.md>) · [Resolve page allocation failures due to insufficient memory when sufficient memory is available →](<04_Resolve_page_allocation_failures_d.md>) · section 3/5 of [Resolve Out Of Memory issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about out-of-memory situations in SQL Server In-Memory OLTP, how to restore and resolve impacts, resolve page allocation failures, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Obviously, it is best to not get into a low memory or OOM (Out of Memory) situation. Good planning and monitoring can help avoid OOM situations. Still, the best planning does not always foresee what actually happens and you might end up with low memory or OOM. There are two steps to recovering from OOM:  
  
1.  [Open a DAC (Dedicated Administrator Connection)](#bkmk_openDAC)  
  
2.  [Take corrective action](#bkmk_takeCorrectiveAction)  

###  <a name="bkmk_openDAC"></a> Open a DAC (Dedicated Administrator Connection)  
 SQL Server provides a dedicated administrator connection (DAC). The DAC allows an administrator to access a running instance of SQL Server Database Engine to troubleshoot problems on the server-even when the server is unresponsive to other client connections. The DAC is available through the `sqlcmd` utility and SQL Server Management Studio.  
  
 For guidance on using DAC through SSMS or `sqlcmd`, refer to [Diagnostic Connection for Database Administrators](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/diagnostic-connection-for-database-administrators).  
  
###  <a name="bkmk_takeCorrectiveAction"></a> Take corrective action  
 To resolve your OOM condition you need to either free up existing memory by reducing usage, or make more memory available to your in-memory tables.  
  
#### Free up existing memory  
  
##### Delete non-essential memory optimized table rows and wait for garbage collection  
 You can remove non-essential rows from a memory optimized table. The garbage collector returns the memory used by these rows to available memory. In-memory OLTP engine collects garbage rows aggressively. However, a long running transaction can prevent garbage collection. For example, if you have a transaction that runs for 5 minutes, any row versions created due to update/delete operations while the transaction was active can't be garbage collected.  
  
##### Move one or more rows to a disk-based table  
 The following TechNet articles provide guidance on moving rows from a memory-optimized table to a disk-based table.  
  
-   [Application-Level Partitioning](<../application_level_partitioning.md>)  
  
-   [Application Pattern for Partitioning Memory-Optimized Tables](<../application_pattern_for_partitioning_memory_o/_index.md>)  
  
#### Increase available memory  
  
##### Increase value of MAX_MEMORY_PERCENT on the resource pool  
 If you have not created a named resource pool for your in-memory tables you should do that and bind your In-Memory OLTP databases to it. See the topic [Bind a Database with Memory-Optimized Tables to a Resource Pool](<../bind_a_database_with_memory_optimized_tables/_index.md>) for guidance on creating and binding your In-Memory OLTP databases to a resource pool.  
  
 If your In-Memory OLTP database is bound to a resource pool you may be able to increase the percent of memory the pool can access. See the sub-topic [Change MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on an existing pool](<../bind_a_database_with_memory_optimized_tables/_index.md>) for guidance on changing the value of MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT for a resource pool.  
  
 Increase the value of MAX_MEMORY_PERCENT.   
This code snippet changes MAX_MEMORY_PERCENT for the resource pool PoolHk to 70% of installed memory.  
  
> **Important**
>  If the server is running on a VM and is not dedicated, set the value of MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT to the same value.   
> See the topic [Best Practices using In-Memory OLTP in a VM environment](#bkmk_VMs) for more information.  
  
```sql  
-- disable resource governor  
ALTER RESOURCE GOVERNOR DISABLE  
  
-- change the value of MAX_MEMORY_PERCENT  
ALTER RESOURCE POOL PoolHk  
WITH  
     ( MAX_MEMORY_PERCENT = 70 )  
GO  
  
-- reconfigure the Resource Governor to enabled it
ALTER RESOURCE GOVERNOR RECONFIGURE  
GO  
```  
  
 For information on maximum values for MAX_MEMORY_PERCENT see the topic section [Percent of memory available for memory-optimized tables and indexes](<../bind_a_database_with_memory_optimized_tables/_index.md>).  
  
##### Install additional memory  
 Ultimately the best solution, if possible, is to install additional physical memory. If you do this, remember that you will probably be able to also increase the value of MAX_MEMORY_PERCENT (see the sub-topic [Change MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on an existing pool](<../bind_a_database_with_memory_optimized_tables/_index.md>)) since SQL Server won't likely need more memory, allowing you to make most if not all of the newly installed memory available to the resource pool.  
  
> **Important**
>  If the server is running on a VM and is not dedicated, set the value of MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT to the same value.   
> See the topic [Best Practices using In-Memory OLTP in a VM environment](#bkmk_VMs) for more information.
