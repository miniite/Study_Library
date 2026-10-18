---
id: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/03_Comparing_when_to_use_each_index_t"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Indexes on Memory-Optimized Tables - Comparing when to use each index type

[← Duplicate index key values](<02_Duplicate_index_key_values.md>) · [Summary table to compare index use scenarios →](<04_Summary_table_to_compare_index_use.md>) · section 3/4 of [Indexes on Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how an index on a memory-optimized table differs from a traditional index on a disk-based table in SQL Server and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The nature of your particular queries determines which type of index is the best choice.  

When implementing memory-optimized tables in an existing application, the general recommendation is to start with nonclustered indexes, as their capabilities more closely resemble the capabilities of traditional clustered and nonclustered indexes on disk-based tables. 
  
### Recommendations for nonclustered index use  
  
A nonclustered index is preferable over a hash index when:  
  
- Queries have an `ORDER BY` clause on the indexed column.  
- Queries where only the leading column(s) of a multi-column index is tested.  
- Queries test the indexed column by use of a `WHERE` clause with:  
  - An inequality: `WHERE StatusCode != 'Done'`  
  - A value range scan: `WHERE Quantity >= 100`  
  
In all the following SELECTs, a nonclustered index is preferable over a hash index:  

```sql
SELECT CustomerName, Priority, Description 
FROM SupportEvent  
WHERE StartDateTime > DateAdd(day, -7, GetUtcDate());  

SELECT StartDateTime, CustomerName  
FROM SupportEvent  
ORDER BY StartDateTime DESC; -- ASC would cause a scan.

SELECT CustomerName  
FROM SupportEvent  
WHERE StartDateTime = '2016-02-26';  
```
  
### Recommendations for hash index use   
  
[Hash indexes](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>) are primarily used for point lookups and not for range scans.

A hash index is preferable over a nonclustered index when queries use equality predicates, and the `WHERE` clause maps to all index key columns, as in the following example:  
  
```sql
SELECT CustomerName 
FROM SupportEvent  
WHERE SupportEngineerName = 'Liz';
```  

### Multi-column index  
  
A multi-column index could be a nonclustered index or a hash index. Suppose the index columns are col1 and col2. Given the following `SELECT` statement, only the nonclustered index would be useful to the query optimizer:  
  
```sql
SELECT col1, col3  
FROM MyTable_memop  
WHERE col1 = 'dn';  
```

The hash index needs the `WHERE` clause to specify an equality test for each of the columns in its key. Else the hash index is not useful to the query optimizer.  
  
Neither index type is useful if the `WHERE` clause specifies only the second column in the index key.
