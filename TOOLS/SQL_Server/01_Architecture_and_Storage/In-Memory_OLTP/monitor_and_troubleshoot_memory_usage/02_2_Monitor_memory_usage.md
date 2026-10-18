---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/monitor_and_troubleshoot_memory_usage/02_2_Monitor_memory_usage"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/monitor-and-troubleshoot-memory-usage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and troubleshoot memory usage with in-memory OLTP - 2. Monitor memory usage

[← 1. Create a sample database with memory-optimized tables](<01_1_Create_a_sample_database_with_me.md>) · [Troubleshoot memory issues →](<03_Troubleshoot_memory_issues.md>) · section 2/3 of [Monitor and troubleshoot memory usage with in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about monitoring and troubleshooting In-Memory OLTP memory usage, which has different patterns than disk-based tables in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/monitor-and-troubleshoot-memory-usage](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/monitor-and-troubleshoot-memory-usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### <a id="bkmk_UsingSSMS"></a> Monitor memory usage with SQL Server Management Studio
 Since SQL Server 2014 (12.x), SQL Server Management Studio has built-in standard reports to monitor the memory consumed by in-memory tables. You can access these reports using **Object Explorer**. You can also use the object explorer to monitor memory consumed by individual memory-optimized tables.  
  
#### Consumption at the database level

 You can monitor memory use at the database level as follows.  
  
1. Launch SQL Server Management Studio and connect to your SQL Server or SQL managed instance.
  
1. In **Object Explorer**, right-click the database you want reports on.  
  
1. In the context menu select, **Reports** -> **Standard Reports** -> **Memory Usage By Memory Optimized Objects**  
  
 ![Screenshot showing the Object Explorer with Reports > Standard Reports > Memory Usage By Memory Optimized Objects selected.](<../../../_media/memory_usage_by_memory_optimized_objects_1cdbc1.gif>)
  
 This report shows memory consumption by the database we created above.  
  
 ![Screenshot of the Total Memory Usage By Memory Optimized Objects report.](<../../../_media/total_memory_usage_by_memory_optimized_o_895f6d.gif>)
  
### <a id="bkmk_UsingDMVs"></a> Monitor memory usage with DMVs

 There are many DMVs available to monitor memory consumed by memory-optimized tables, indexes, system objects, and by run-time structures.  
  
#### Memory consumption by memory-optimized tables and indexes
 You can find memory consumption for all user tables, indexes, and system objects by querying `sys.dm_db_xtp_table_memory_stats` as shown here.  
  
```sql  
SELECT object_name(object_id) AS [Name]
     , *  
   FROM sys.dm_db_xtp_table_memory_stats;
```  
  
 **Sample Output**  
  
```output
Name       object_id   memory_allocated_for_table_kb memory_used_by_table_kb memory_allocated_for_indexes_kb memory_used_by_indexes_kb  
---------- ----------- ----------------------------- ----------------------- ------------------------------- -------------------------  
t3         629577281   0                             0                       128                             0  
t1         565577053   1372928                       1200008                 7872                            1942  
t2         597577167   0                             0                       128                             0  
NULL       -6          0                             0                       2                               2  
NULL       -5          0                             0                       24                              24  
NULL       -4          0                             0                       2                               2  
NULL       -3          0                             0                       2                               2  
NULL       -2          192                           25                      16                              16  
```  
  
 For more information, see [sys.dm_db_xtp_table_memory_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-table-memory-stats-transact-sql).  
  
#### Memory consumption by internal system structures

 Memory is also consumed by system objects, such as transactional structures, buffers for data and delta files, garbage collection structures, and more. You can find the memory used for these system objects by querying `sys.dm_xtp_system_memory_consumers` as shown here.  
  
```sql  
SELECT memory_consumer_desc  
     , allocated_bytes/1024 AS allocated_bytes_kb  
     , used_bytes/1024 AS used_bytes_kb  
     , allocation_count  
   FROM sys.dm_xtp_system_memory_consumers  
```  
  
 **Sample Output**  
  
```output
memory_consumer_ desc allocated_bytes_kb   used_bytes_kb        allocation_count  
------------------------- -------------------- -------------------- ----------------  
VARHEAP                   0                    0                    0  
VARHEAP                   384                  0                    0  
DBG_GC_OUTSTANDING_T      64                   64                   910  
ACTIVE_TX_MAP_LOOKAS      0                    0                    0  
RECOVERY_TABLE_CACHE      0                    0                    0  
RECENTLY_USED_ROWS_L      192                  192                  261  
RANGE_CURSOR_LOOKSID      0                    0                    0  
HASH_CURSOR_LOOKASID      128                  128                  455  
SAVEPOINT_LOOKASIDE       0                    0                    0  
PARTIAL_INSERT_SET_L      192                  192                  351  
CONSTRAINT_SET_LOOKA      192                  192                  646  
SAVEPOINT_SET_LOOKAS      0                    0                    0  
WRITE_SET_LOOKASIDE       192                  192                  183  
SCAN_SET_LOOKASIDE        64                   64                   31  
READ_SET_LOOKASIDE        0                    0                    0  
TRANSACTION_LOOKASID      448                  448                  156  
PGPOOL:256K               768                  768                  3  
PGPOOL: 64K               0                    0                    0  
PGPOOL:  4K               0                    0                    0  
```  
  
 For more information, see [sys.dm_xtp_system_memory_consumers)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xtp-system-memory-consumers-transact-sql).  
  
#### Memory consumption at run-time when accessing memory-optimized tables

 You can determine the memory consumed by run time structures, such as the procedure cache with the following query: run this query to get the memory used by run-time structures such as for the procedure cache. All run-time structures are tagged with XTP.  
  
```sql  
SELECT memory_object_address  
     , pages_in_bytes  
     , bytes_used  
     , type  
   FROM sys.dm_os_memory_objects WHERE type LIKE '%xtp%'  
```  
  
 **Sample Output**  
  
```output
memory_object_address pages_ in_bytes bytes_used type  
--------------------- ------------------- ---------- ----  
0x00000001F1EA8040    507904              NULL       MEMOBJ_XTPDB  
0x00000001F1EAA040    68337664            NULL       MEMOBJ_XTPDB  
0x00000001FD67A040    16384               NULL       MEMOBJ_XTPPROCCACHE  
0x00000001FD68C040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD284040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD302040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD382040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD402040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD482040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD502040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001FD67E040    16384               NULL       MEMOBJ_XTPPROCPARTITIONEDHEAP  
0x00000001F813C040    8192                NULL       MEMOBJ_XTPBLOCKALLOC  
0x00000001F813E040    16842752            NULL       MEMOBJ_XTPBLOCKALLOC  
```  
  
 For more information, see [sys.dm_os_memory_objects (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-memory-objects-transact-sql).  
  
#### Memory consumed by In-Memory OLTP engine across the instance

 Memory allocated to the In-Memory OLTP engine and the memory-optimized objects is managed the same way as any other memory consumer within a SQL Server instance. The clerks of type MEMORYCLERK_XTP accounts for all the memory allocated to In-Memory OLTP engine. Use the following query to find all the memory used by the In-Memory OLTP engine.  
  
   ```sql  
   -- This DMV accounts for all memory used by the in-memory engine  
   SELECT type  
      , name  
      , memory_node_id  
      , pages_kb/1024 AS pages_MB   
      FROM sys.dm_os_memory_clerks WHERE type LIKE '%xtp%'  
   ```  
  
The following sample output shows that the memory allocated is 18 MB system-level memory and 1358 MB allocated to `database_id` = 5. Since this database is mapped to a dedicated resource pool, this memory is accounted for in that resource pool.  
  
   ```output
   type                 name       memory_node_id pages_MB  
   -------------------- ---------- -------------- --------------------  
   MEMORYCLERK_XTP      Default    0              18  
   MEMORYCLERK_XTP      DB_ID_5    0              1358  
   MEMORYCLERK_XTP      Default    64             0  
   ```  
  
 For more information, see [sys.dm_os_memory_clerks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-memory-clerks-transact-sql).

## 3. Manage memory consumed by memory-optimized objects

You can control the total memory consumed by memory-optimized tables by binding it to a named resource pool. For more information, see [Bind a database with memory-optimized tables to a resource pool](<../bind_a_database_with_memory_optimized_tables/_index.md>).
