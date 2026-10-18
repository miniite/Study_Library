---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/introduction_to_memory_optimized_tables/02_Performance_and_Scalability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to Memory-Optimized Tables - Performance and Scalability

[← Accessing Data in Memory-Optimized Tables](<01_Accessing_Data_in_Memory_Optimized.md>) · [Row-Level Security in Memory-Optimized Tables →](<03_Row_Level_Security_in_Memory_Optim.md>) · section 2/3 of [Introduction to Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about memory-optimized tables, which are durable and support transactions that are atomic, consistent, isolated, and durable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following factors affect the performance gains that can be achieved with In-Memory OLTP:  
  
*Communication:* An application using many short stored procedure calls might see a smaller performance gain compared to an application with fewer calls and more functionality implemented in each stored procedure.  
  
*Transact-SQL Execution:* In-Memory OLTP achieves the best performance when using natively compiled stored procedures rather than interpreted stored procedures or query execution. There can be a benefit to accessing memory-optimized tables from such stored procedures.  
  
*Range Scan vs Point Lookup:* Memory-optimized nonclustered indexes support range scans and ordered scans. For point lookups, memory-optimized hash indexes have better performance than memory-optimized nonclustered indexes. Memory-optimized nonclustered indexes have better performance than disk-based indexes.

- Starting in SQL Server 2016, the query plan for a memory-optimized table can scan the table in parallel. This improves the performance of analytical queries.
  - Hash indexes also became scannable in parallel in SQL Server 2016.
  - Nonclustered indexes also became scannable in parallel in SQL Server 2016.
  
*Index operations:* Index operations aren't logged, and they exist only in memory.  
  
*Concurrency:* Applications whose performance is affected by engine-level concurrency, such as latch contention or blocking, improves significantly when the application moves to In-Memory OLTP.  
  
The following table lists the performance and scalability issues that are commonly found in relational databases and how In-Memory OLTP can improve performance.  
  
|Issue|In-Memory OLTP Impact|  
|-----------|----------------------------|  
|Performance<br /><br /> High resource (CPU, I/O, network, or memory) usage.|CPU<br /> Natively compiled stored procedures can lower CPU usage significantly because they require fewer instructions to execute a Transact-SQL statement compared to interpreted stored procedures.<br /><br /> In-Memory OLTP can help reduce the hardware investment in scaled-out workloads because one server can potentially deliver the throughput of multiple servers.<br /><br /> I/O<br /> If you encounter an I/O bottleneck from processing to data or index pages, In-Memory OLTP may reduce the bottleneck. Additionally, the checkpointing of In-Memory OLTP objects is continuous and doesn't lead to sudden increases in I/O operations. However, if the working set of the performance critical tables doesn't fit in memory, In-Memory OLTP doesn't apply because it requires data to be memory resident. If you encounter an I/O bottleneck in logging, In-Memory OLTP can reduce the bottleneck because it does less logging. If one or more memory-optimized tables are configured as non-durable tables, you can eliminate logging for data.<br /><br /> Memory<br /> In-Memory OLTP doesn't offer any performance benefit. In-Memory OLTP can put extra pressure on memory as the objects need to be memory resident.<br /><br /> Network<br /> In-Memory OLTP doesn't offer any performance benefit. The data needs to be communicated from data tier to application tier.|  
|Scalability<br /><br /> Most scaling issues in SQL Server applications are caused by concurrency issues such as contention in locks, latches, and spinlocks.|Latch Contention<br /> A typical scenario is contention on the last page of an index when inserting rows concurrently in key order. Because In-Memory OLTP doesn't take latches when accessing data, the scalability issues related to latch contentions are fully removed.<br /><br /> Spinlock Contention<br /> Because In-Memory OLTP doesn't take latches when accessing data, the scalability issues related to spinlock contentions are fully removed.<br /><br /> Locking Related Contention<br /> If your database application encounters blocking issues between read and write operations, In-Memory OLTP removes the blocking issues because it uses a new form of optimistic concurrency control to implement all transaction isolation levels. In-Memory OLTP doesn't use TempDB to store row versions.<br /><br /> If the scaling issue is caused by conflict between two write operations, such as two concurrent transactions trying to update the same row, In-Memory OLTP lets one transaction succeed and fails the other transaction. The failed transaction must be resubmitted either explicitly or implicitly, retrying the transaction. In either case, you need to make changes to the application.<br /><br /> If your application experiences frequent conflicts between two write operations, the value of optimistic locking is diminished. The application isn't suitable for In-Memory OLTP. Most OLTP applications don't have write conflicts unless the conflict is the result of lock escalation.|
