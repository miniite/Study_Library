---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/in_memory_oltp_garbage_collection"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/in-memory-oltp-garbage-collection"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# In-Memory OLTP Garbage Collection

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/in-memory-oltp-garbage-collection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about garbage collection in In-Memory OLTP in SQL Server. If a transaction that is no longer active deletes a row, it is subject to garbage collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/in-memory-oltp-garbage-collection](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/in-memory-oltp-garbage-collection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  A data row is considered stale if it was deleted by a transaction that is no longer active. A stale row is eligible for garbage collection. The following are characteristics of garbage collection in In-Memory OLTP:  
  
-   Non-blocking. Garbage collection is distributed over time with minimal impact on the workload.  
  
-   Cooperative. User transactions participate in garbage collection with main garbage-collection thread.  
  
-   Efficient. User transactions delink stale rows in the access path (the index) being used. This reduces the work required when the row is finally removed.  
  
-   Responsive. Memory pressure leads to aggressive garbage collection.  
  
-   Scalable. After commit, user transactions do part of the work of garbage collection. The more transaction activity, the more the transactions delink stale rows.  
  
 Garbage collection is controlled by the main garbage collection thread. The main garbage collection thread runs every minute, or when the number of committed transactions exceeds an internal threshold. The task of the garbage collector is to:  
  
-   Identify transactions that have deleted or updated a set of rows and have committed before the oldest active transaction.  
  
-   Identity row versions created by these old transactions.  
  
-   Group old rows into one or more units of 16 rows each. This is done to distribute the work of the garbage collector into smaller units.  
  
-   Move these work units into the garbage collection queue, one for each scheduler. Refer to the garbage collector DMVs for the details: [sys.dm_xtp_gc_stats &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xtp-gc-stats-transact-sql), [sys.dm_db_xtp_gc_cycle_stats &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-gc-cycle-stats-transact-sql), and [sys.dm_xtp_gc_queue_stats &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xtp-gc-queue-stats-transact-sql).  
  
 After a user transaction commits, it identifies all queued items associated with the scheduler it ran on and then releases the memory. If the garbage collection queue on the scheduler is empty, it searches for any non-empty queue in the current NUMA node. If there is low transactional activity and there is memory pressure, the main garbage-collection thread can access garbage collect rows from any queue. If there is no transactional activity after (for example) deleting a large number of rows and there is no memory pressure, the deleted rows will not be garbage collected until the transactional activity resumes or there is memory pressure.  
  
## Related content

- [Managing Memory for In-Memory OLTP](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2016/dn465872(v=sql.130))
