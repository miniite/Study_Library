---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/11_Documentation_guide_for_memory_opt"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - Documentation guide for memory-optimized tables

[← Advanced considerations for natively compiled modules](<10_Advanced_considerations_for_native.md>) · [overview ↑](<_index.md>) · section 11/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Refer to these other articles that discuss special considerations for memory-optimized tables:  
  
- [Migrating to In-Memory OLTP](<../plan_your_adoption_of_in_memory_oltp_features/_index.md>)  
  - [Determining if a Table or Stored Procedure Should Be Ported to In-Memory OLTP](<../determining_if_a_table_or_stored_procedure_sh/_index.md>)  
  - The Transaction Performance Analysis report in SQL Server Management Studio helps you evaluate if In-Memory OLTP will improve your database application's performance.  
  - Use the [Memory Optimization Advisor](<../memory_optimization_advisor.md>) to help you migrate the disk-based database table to In-Memory OLTP.   
- [Backup, Restore, and Recovery of Memory-Optimized Tables](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2016/dn624160(v=sql.130))  
  - The storage used by memory-optimized tables can be much larger than its size in memory, and it affects the size of the database backup.  
- [Transactions with Memory-Optimized Tables](<../transactions_with_memory_optimized_tables/_index.md>)  
  - Includes information about retry logic in T-SQL, for transactions on memory-optimized tables.  
- [Transact-SQL Support for In-Memory OLTP](<../transact_sql_support_for_in_memory_oltp.md>)  
  - Supported and unsupported T-SQL and data types, for memory-optimized tabled and native procs.  
- [Bind a Database with Memory-Optimized Tables to a Resource Pool](<../bind_a_database_with_memory_optimized_tables/_index.md>), which discusses an optional advanced consideration.  

<a name="documentation-guide-for-native-procs-42b"></a>

## Documentation guide for native procs

The following article, and its children articles in the table of contents (TOC), explain the details about natively compiled stored procedures.

- [Natively compiled stored procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>)
  
<a name="related-links-43f"></a>

## Related links

- Initial article: [In-Memory OLTP (In-Memory Optimization)](<../overview_and_usage_scenarios/_index.md>)  
    
Here are articles that offer code to demonstrate the performance gains you can achieve by using In-Memory OLTP:  
  
- [Demonstration: Performance Improvement of In-Memory OLTP](<../demonstration_performance_improvement_of_in_m.md>) offers a small-scale demonstration of the larger potential performance gains.  
- [Sample Database for In-Memory OLTP](<../sample_database_for_in_memory_oltp/_index.md>) offers a larger scale demonstration.
