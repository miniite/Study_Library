---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/08_Trade_offs_of_In_Memory_features"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - Trade-offs of In-Memory features

[← How In-Memory OLTP features work so much faster](<07_How_In_Memory_OLTP_features_work_s.md>) · [Advanced considerations for memory-optimized tables →](<09_Advanced_considerations_for_memory.md>) · section 8/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As is common in computer science, the performance gains provided by the In-Memory features are a trade-off. The better features bring benefits that are more valuable than the extra costs of the feature. You can find comprehensive guidance about the trade-offs at:

- [Plan your adoption of In-Memory OLTP Features in SQL Server](<../plan_your_adoption_of_in_memory_oltp_features/_index.md>)

The rest of this section lists some of the major planning and trade-off considerations.
  
<a name="trade-offs-of-memory-optimized-tables-37d"></a>  
  
### Trade-offs of memory-optimized tables  
  
  
**Estimate memory:** You must estimate the amount of active memory that your memory-optimized table will consume. Your computer system must have adequate memory capacity to host a memory-optimized table. For details see:  
  
- [Monitor and Troubleshoot Memory Usage](<../monitor_and_troubleshoot_memory_usage/_index.md>)  
- [Estimate Memory Requirements for Memory-Optimized Tables](<../estimate_memory_requirements_for_memory_optim/_index.md>)  
- [Table and Row Size in Memory-Optimized Tables](<../table_and_row_size_in_memory_optimized_tables/_index.md>)  
  
  
**Partition your large table:** One way to meet the demand for lots of active memory is to partition your large table into parts in-memory that store *hot recent* data rows versus other parts on the disk that store *cold legacy* rows (such as sales orders that have been fully shipped and completed). This partitioning is a manual process of design and implementation. See:  
  
- [Application-Level Partitioning](<../application_level_partitioning.md>)  
- [Application Pattern for Partitioning Memory-Optimized Tables](<../application_pattern_for_partitioning_memory_o/_index.md>)  
  
<a name="trade-offs-of-native-procs-38p"></a>  
  
### Trade-offs of native procs  
  
- A natively compiled stored procedure cannot access a disk-based table. A native proc can access only memory-optimized tables.  
- When a native proc runs for its first time after the server or database was most recently brought back online, the native proc must be recompiled one time. This causes a delay before the native proc starts to run.  
  
<a name="advanced-considerations-for-memory-optimized-tables-39n"></a>
