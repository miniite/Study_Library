---
id: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/hash_indexes_for_memory_optimized_tables/02_Too_many_duplicate_values_in_the_i"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/hash-indexes-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshooting Hash Indexes for Memory-Optimized Tables - Too many duplicate values in the index?

[← Prerequisite + Practical numbers](<01_Prerequisite_Practical_numbers.md>) · [Troubleshooting hash index bucket count →](<03_Troubleshooting_hash_index_bucket.md>) · section 2/3 of [Troubleshooting Hash Indexes for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use this information to troubleshoot hash indexes for memory-optimized tables in SQL Server and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/hash-indexes-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/hash-indexes-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the hash indexed values have a high rate of duplicates, the hash buckets suffer longer chains.  
  
Assume you have the same SupportEvent table from the earlier T-SQL syntax code block. The following T-SQL code demonstrates how you can find and display the ratio of *all* values to *unique* values:  
  
```sql
-- Calculate ratio of:  Rows / Unique_Values.  
DECLARE @allValues float(8) = 0.0, @uniqueVals float(8) = 0.0;  
  
SELECT @allValues = Count(*) FROM SupportEvent;  
  
SELECT @uniqueVals = Count(*) FROM  
  (SELECT DISTINCT SupportEngineerName  
      FROM SupportEvent) as d;  
  
    -- If (All / Unique) >= 10.0, use a nonclustered index, not a hash.   
SELECT Cast((@allValues / @uniqueVals) as float) as [All_divby_Unique];  
go  
```
  
- A ratio of 10.0 or higher means a hash would be a poor type of index. Consider using a nonclustered index instead,
