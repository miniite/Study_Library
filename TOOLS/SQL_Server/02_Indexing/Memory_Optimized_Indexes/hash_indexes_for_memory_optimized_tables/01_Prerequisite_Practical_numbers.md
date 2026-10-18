---
id: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/hash_indexes_for_memory_optimized_tables/01_Prerequisite_Practical_numbers"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/hash-indexes-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshooting Hash Indexes for Memory-Optimized Tables - Prerequisite + Practical numbers

[← overview](<_index.md>) · [Too many duplicate values in the index? →](<02_Too_many_duplicate_values_in_the_i.md>) · section 1/3 of [Troubleshooting Hash Indexes for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use this information to troubleshoot hash indexes for memory-optimized tables in SQL Server and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/hash-indexes-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/hash-indexes-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisite

Important context information for understanding this article is available at:  
  
- [Indexes for Memory-Optimized Tables](<../indexes_for_memory_optimized_tables/_index.md>)
- [Hash Indexes for Memory-Optimized Tables](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>)

When creating a hash index for a memory-optimized table, the number of buckets needs to be specified at create time. In most cases the bucket count would ideally be between 1 and 2 times the number of distinct values in the index key. 

However, even if the **BUCKET_COUNT** is moderately below or above the preferred range, the performance of your hash index is likely to be tolerable or acceptable. 
At minimum, consider giving your hash index a **BUCKET_COUNT** roughly equal to the number of rows you predict your memory-optimized table will grow to have.  
Suppose your growing table has 2,000,000 rows, but the prediction is it'll grow 10 times to 20,000,000 rows. Start with a bucket count that is 10 times the number of rows in the table. This gives you room for an increased quantity of rows.  
  
- Ideally you would increase the bucket count when the quantity of rows reaches the initial bucket count.  
- Even if the quantity of rows grows to five times larger than the bucket count, the performance is still good in most situations.  
  
Suppose a hash index has 10,000,000 distinct key values.  
  
- A bucket count of 2,000,000 would be about as low as you could accept. The degree of performance degradation could be tolerable.
