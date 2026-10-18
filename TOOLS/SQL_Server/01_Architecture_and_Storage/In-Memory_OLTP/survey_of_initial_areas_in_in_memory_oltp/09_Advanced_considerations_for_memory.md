---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/09_Advanced_considerations_for_memory"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - Advanced considerations for memory-optimized tables

[← Trade-offs of In-Memory features](<08_Trade_offs_of_In_Memory_features.md>) · [Advanced considerations for natively compiled modules →](<10_Advanced_considerations_for_native.md>) · section 9/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Indexes for Memory-Optimized Tables](<../../../02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>) are different in some ways from indexes on traditional on-disk tables. Hash Indexes are available only on memory-optimized tables.
    
- [Hash Indexes for Memory-Optimized Tables](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>)
- [Nonclustered Index for Memory-Optimized Tables](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>) 
  
You must plan to ensure there will be sufficient active memory for your planned memory-optimized table and its indexes. See:  
  
- [Creating and Managing Storage for Memory-Optimized Objects](<../creating_and_managing_storage_for_memory_opti.md>)  
  
A memory-optimized table can be declared with DURABILITY = SCHEMA_ONLY:  
  
- This syntax tells the system to discard all data from the memory-optimized table when the database is taken offline. Only the table definition is persisted.  
- When the database is brought back online, the memory-optimized table is loaded back into active memory, empty of data.  
- SCHEMA_ONLY tables can be a superior [alternative to #temporary tables](<../faster_temp_table_and_table_variable_by_using/_index.md>) in tempdb, when many thousands of rows are involved.  
  
Table variables can also be declared as memory-optimized. See:  
  
- [Faster temp table and table variable by using memory optimization](<../faster_temp_table_and_table_variable_by_using/_index.md>)  
  
<a name="advanced-considerations-for-natively-compiled-modules-40k"></a>
