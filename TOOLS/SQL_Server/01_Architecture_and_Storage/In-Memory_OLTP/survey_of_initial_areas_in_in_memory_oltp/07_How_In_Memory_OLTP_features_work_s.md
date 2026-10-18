---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/07_How_In_Memory_OLTP_features_work_s"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - How In-Memory OLTP features work so much faster

[← 6. Execute the native proc](<06_6_Execute_the_native_proc.md>) · [Trade-offs of In-Memory features →](<08_Trade_offs_of_In_Memory_features.md>) · section 7/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following subsections briefly describe how the In-Memory OLTP features work internally to provide improved performance.  
  
  
<a name="how-do-memory-optimized-tables-perform-faster-34q"></a>  
  
### How memory-optimized tables perform faster  
  
  
**Dual nature:** A memory-optimized table has a dual nature: one representation in active memory, and the other on the hard disk. Each transaction is committed to both representations of the table. Transactions operate against the much faster active memory representation. Memory-optimized tables benefit from the greater speed of active memory versus the disk. Further, the greater nimbleness of active memory makes practical a more advanced table structure that is optimized for speed. The advanced structure is also pageless, so it avoids the overhead and contention of latches and spinlocks.  
  
  
**No locks:** The memory-optimized table relies on an *optimistic* approach to the competing goals of data integrity versus concurrency and high throughput. During the transaction, the table does not place locks on any version of the updated rows of data. This can greatly reduce contention in some high volume systems.  
  
  
**Row versions:** Instead of locks, the memory-optimized table adds a new version of an updated row in the table itself, not in tempdb. The original row is kept until after the transaction is committed. During the transaction, other processes can read the original version of the row.  
  
- When multiple versions of a row are created for a disk-based table, row versions are stored temporarily in tempdb.  
  
  
**Less logging:** The before and after versions of the updated rows are held in the memory-optimized table. The pair of rows provides much of the information that is traditionally written to the log file. This enables the system to write less information, and less often, to the log. Yet transactional integrity is ensured.  
  
  
<a name="how-do-native-procs-perform-faster-35x"></a>  
  
### How native procs perform faster  
  
Converting a regular interpreted stored procedure into a natively compiled stored procedure greatly reduces the number of instructions to execute during run time.  
  
  
<a name="trade-offs-of-in-memory-features-36j"></a>
