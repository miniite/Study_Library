---
id: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/04_Summary_table_to_compare_index_use"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Indexes on Memory-Optimized Tables - Summary table to compare index use scenarios

[← Comparing when to use each index type](<03_Comparing_when_to_use_each_index_t.md>) · [overview ↑](<_index.md>) · section 4/4 of [Indexes on Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how an index on a memory-optimized table differs from a traditional index on a disk-based table in SQL Server and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists all operations that are supported by the different index types. *Yes* means that the index can efficiently service the request, and *No* means that the index cannot efficiently satisfy the request. 
  
| Operation | Memory-optimized, <br/> hash | Memory-optimized, <br/> nonclustered | Disk-based, <br/> (non)clustered |  
| :-------- | :--------------------------- | :----------------------------------- | :------------------------------------ |  
| Index Scan, retrieve all table rows. | Yes | Yes | Yes |  
| Index seek on equality predicates (=). | Yes <br/> (Full key is required.) | Yes  | Yes |  
| Index seek on inequality and range predicates <br/> (>, <, <=, >=, `BETWEEN`). | No <br/> (Results in an index scan.) | Yes <sup>1</sup> | Yes |  
| Retrieve rows in a sort order that matches the index definition. | No | Yes | Yes |  
| Retrieve rows in a sort-order that matches the reverse of the index definition. | No | No | Yes |  

<sup>1</sup> For a memory-optimized Nonclustered index, the full key is not required to perform an index seek.

## Automatic index and statistics management

Use solutions such as [Adaptive Index Defrag](https://github.com/Microsoft/tigertoolbox/tree/master/AdaptiveIndexDefrag) to automatically manage index defragmentation and statistics updates for one or more databases. This procedure automatically chooses whether to rebuild or reorganize an index according to its fragmentation level, among other parameters, and update statistics with a linear threshold.

## Related content

- [Index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>)
- [Hash Indexes for Memory-Optimized Tables](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>)
- [Nonclustered Indexes for Memory-Optimized Tables](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>)
- [Adaptive Index Defrag](https://github.com/Microsoft/tigertoolbox/tree/master/AdaptiveIndexDefrag)
