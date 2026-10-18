---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/10_Advanced_considerations_for_native"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - Advanced considerations for natively compiled modules

[← Advanced considerations for memory-optimized tables](<09_Advanced_considerations_for_memory.md>) · [Documentation guide for memory-optimized tables →](<11_Documentation_guide_for_memory_opt.md>) · section 10/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The types of natively compiled modules available through Transact-SQL are:  
  
- Natively compiled stored procedures (native procs).  
- Natively compiled [scalar user-defined functions](<../scalar_user_defined_functions_for_in_memory_o.md>).  
- Natively compiled triggers (native triggers).  
  - Only triggers that are natively compiled are allowed on memory-optimized tables.  
- Natively compiled [table-valued functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine).  
  - [Improving temp table and table variable performance using memory optimization](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/improving-temp-table-and-table-variable-performance-using-memory-optimization)  
  
A natively compiled user defined function (UDF) runs faster than an interpreted UDF. Here are some things to consider with UDFs:  
  
- When a T-SQL SELECT uses a UDF, the UDF is always called once per returned row.  
  - UDFs never run inline, and instead are always called.  
  - The compiled distinction is less significant than is the overhead of repeated calls that is inherent to all UDFs.  
  - Still, the overhead of UDF calls is often acceptable at the practical level.  
  
For test data and explanation about the performance of native UDFs, see:  
  
  - [Soften the RBAR impact with Native Compiled UDFs in SQL Server 2016](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/soften-the-rbar-impact-with-native-compiled-udfs-in-sql-server-2016)  
  
<a name="documentation-guide-for-memory-optimized-tables-41z"></a>
