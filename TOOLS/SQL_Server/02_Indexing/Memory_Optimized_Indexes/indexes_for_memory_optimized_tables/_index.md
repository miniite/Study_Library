---
id: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Indexes on Memory-Optimized Tables

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how an index on a memory-optimized table differs from a traditional index on a disk-based table in SQL Server and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

All memory-optimized tables must have at least one index, because it is the indexes that connect the rows together. On a memory-optimized table, every index is also memory-optimized. There are several ways in which an index on a memory-optimized table differs from a traditional index on a disk-base table:  

- Data rows are not stored on pages, so there is no collection of pages or extents, no partitions or allocation units that can be referenced to get all the pages for a table. There is the concept of index pages for one of the available types of indexes, but they are stored differently than indexes for disk-based tables. They do not accrue the traditional type of fragmentation within a page, so they have no fillfactor.
- Changes made to indexes on memory-optimized tables during data manipulation are never written to disk. Only the data rows, and changes to the data, are written to the transaction log. 
- Memory-optimized indexes are rebuilt when the database is brought back online. 

All indexes on memory-optimized tables are created based on the index definitions during database recovery.

The index must be one of the following:  
  
- Hash index  
- Memory-optimized Nonclustered index (meaning the default internal structure of a B-tree) 
  
*Hash* indexes are discussed in more detail in [Hash Indexes for Memory-Optimized Tables](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).  
*Nonclustered* indexes are discussed in more detail in [Nonclustered Index for Memory-Optimized Tables](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).  
*Columnstore* indexes are discussed in [another article](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>).

## Sections (read in order)

1. [Syntax for memory-optimized indexes](<01_Syntax_for_memory_optimized_indexe.md>)
2. [Duplicate index key values](<02_Duplicate_index_key_values.md>)
3. [Comparing when to use each index type](<03_Comparing_when_to_use_each_index_t.md>)
4. [Summary table to compare index use scenarios](<04_Summary_table_to_compare_index_use.md>)
