---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/estimate_memory_requirements_for_memory_optim/02_Detailed_Computation_of_Memory_Req"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimate Memory Requirements for Memory-Optimized Tables - Detailed Computation of Memory Requirements

[← Basic Guidance for Estimating Memory Requirements](<01_Basic_Guidance_for_Estimating_Memo.md>) · [Memory fragmentation →](<03_Memory_fragmentation.md>) · section 2/3 of [Estimate Memory Requirements for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about memory use and management scenarios for memory-optimized tables in SQL Server, which require sufficient memory for all the rows and indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Example memory-optimized table](<_index.md>)  
  
- [Memory for the table](<_index.md>)  
  
- [Memory for indexes](<_index.md>)  
  
- [Memory for row versioning](<_index.md>)  
  
- [Memory for table variables](<_index.md>)  
  
- [Memory for growth](<_index.md>)  
  
###  <a name="bkmk_ExampleTable"></a> Example memory-optimized table  

Consider the following memory-optimized table schema:
  
```sql  
CREATE TABLE t_hk
(  
  col1 int NOT NULL  PRIMARY KEY NONCLUSTERED,  

  col2 int NOT NULL  INDEX t1c2_index   
      HASH WITH (bucket_count = 5000000),  

  col3 int NOT NULL  INDEX t1c3_index   
      HASH WITH (bucket_count = 5000000),  

  col4 int NOT NULL  INDEX t1c4_index   
      HASH WITH (bucket_count = 5000000),  

  col5 int NOT NULL  INDEX t1c5_index NONCLUSTERED,  

  col6 char (50) NOT NULL,  
  col7 char (50) NOT NULL,   
  col8 char (30) NOT NULL,   
  col9 char (50) NOT NULL  

)   WITH (memory_optimized = on)  ;
GO  
```  

Using this schema, let's determine the minimum memory needed for this memory-optimized table. 
  
###  <a name="bkmk_MemoryForTable"></a> Memory for the table  

A memory-optimized table row has three parts:
  
- **Timestamps**   
    Row header/timestamps = 24 bytes. 
  
- **Index pointers**   
    For each hash index in the table, each row has an 8-byte address pointer to the next row in the index. Since there are four indexes, each row allocates 32 bytes for index pointers (an 8-byte pointer for each index). 
  
- **Data**   
    The size of the data portion of the row is determined by summing the type size for each data column. In our table we have five 4-byte integers, three 50-byte character columns, and one 30-byte character column. Therefore the data portion of each row is 4 + 4 + 4 + 4 + 4 + 50 + 50 + 30 + 50 or 200 bytes. 
  
The following is a size computation for 5,000,000 (5 million) rows in a memory-optimized table. The total memory used by data rows is estimated as follows:  
  
#### Memory for the table's rows  
  
From the above calculations, the size of each row in the memory-optimized table is 24 + 32 + 200, or 256 bytes. Since we have 5 million rows, the table consumes 5,000,000 * 256 bytes, or 1,280,000,000 bytes - approximately 1.28 GB. 
  
###  <a name="bkmk_IndexMemory"></a> Memory for indexes  

#### Memory for each hash index  
  
Each hash index is a hash array of 8-byte address pointers. The size of the array is best determined by the number of unique index values for that index. In the current example, the number of unique Col2 values is a good starting point for the array size for the t1c2_index. A hash array that is too large wastes memory. A hash array that is too small slows performance since there are too many collisions by index values that hash to the same index entry.
  
Hash indexes achieve very fast equality lookups such as:  
  
```sql  
SELECT * FROM t_hk  
   WHERE Col2 = 3;
```  
  
Nonclustered indexes are faster for range lookups such as:  
  
```sql  
SELECT * FROM t_hk  
   WHERE Col2 >= 3;
```  
  
If you're migrating a disk-based table you can use the following to determine the number of unique values for the index t1c2_index. 
  
```sql
SELECT COUNT(DISTINCT [Col2])  
  FROM t_hk;
```  
  
If you're creating a new table, you need to estimate the array size or gather data from your testing prior to deployment. 
  
For information on how hash indexes work in In-Memory OLTP memory-optimized tables, see [Hash Indexes](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2016/dn133190(v=sql.130)). 
  
#### Setting the hash index array size  
  
The hash array size is set by `(bucket_count= value)` where `value` is an integer value greater than zero. If `value` isn't a power of 2, the actual bucket_count is rounded up to the next closest power of 2. In our example table, (bucket_count = 5000000), since 5,000,000 isn't a power of 2, the actual bucket count rounds up to 8,388,608 (2^23). You must use this number, not 5,000,000 when calculating memory needed by the hash array. 
  
Thus, in our example, the memory needed for each hash array is:  
  
8,388,608 * 8 = 2^23 \* 8 = 2^23 \* 2^3 = 2^26 = 67,108,864 or approximately 64 MB. 
  
Since we have three hash indexes, the memory needed for the hash indexes is 3 * 64 MB = 192 MB. 
  
#### Memory for nonclustered indexes  
  
Nonclustered indexes are implemented as Bw-trees with the inner nodes containing the index value and pointers to subsequent nodes. Leaf nodes contain the index value and a pointer to the table row in memory.

Unlike hash indexes, nonclustered indexes don't have a fixed bucket size. The index grows and shrinks dynamically with the data. 
  
Memory needed by nonclustered indexes can be computed as follows:  
  
- **Memory allocated to nonleaf nodes**   
    For a typical configuration, the memory allocated to nonleaf nodes is a small percentage of the overall memory taken by the index. This is so small it can safely be ignored. 
  
- **Memory for leaf nodes**   
    The leaf nodes have one row for each unique key in the table that points to the data rows with that unique key. If you have multiple rows with the same key (that is, you have a nonunique nonclustered index), there's only one row in the index leaf node that points to one of the rows with the other rows linked to each other. Thus, the total memory required can be approximated by:
  - memoryForNonClusteredIndex = (pointerSize + sum(keyColumnDataTypeSizes)) * rowsWithUniqueKeys  
  
 Nonclustered indexes are best when used for range lookups, as exemplified by the following query:  
  
```sql  
SELECT * FROM t_hk  
   WHERE c2 > 5;  
```  
  
###  <a name="bkmk_MemoryForRowVersions"></a> Memory for row versioning

To avoid locks, In-Memory OLTP uses optimistic concurrency when updating or deleting rows. This means that when a row is updated, another version of the row is created. In addition, deletes are logical - the existing row is marked as deleted, but not removed immediately. The system keeps old row versions (including deleted rows) available until all transactions that could possibly use the version finish execution. 
  
Because there may be many more rows in memory at any time waiting for the garbage collection cycle to release their memory, you must have sufficient memory to accommodate these other rows. 
  
The number of extra rows can be estimated by computing the peak number of row updates and deletions per second, then multiplying that by the number of seconds the longest transaction takes (minimum of 1). 
  
That value is then multiplied by the row size to get the number of bytes you need for row versioning. 
  
`rowVersions = durationOfLongestTransactionInSeconds * peakNumberOfRowUpdatesOrDeletesPerSecond`  
  
Memory needs for stale rows is then estimated by multiplying the number of stale rows by the size of a memory-optimized table row. For more information, see [Memory for the table](<_index.md>).
  
`memoryForRowVersions = rowVersions * rowSize`  
  
###  <a name="bkmk_TableVariables"></a> Memory for table variables
  
Memory used for a table variable is released only when the table variable goes out of scope. Deleted rows, including rows deleted as part of an update, from a table variable aren't subject to garbage collection. No memory is released until the table variable exits scope. 
  
Table variables defined in a large SQL batch instead of in a stored procedure, and used in many transactions can consume a large amount of memory. Because they aren't garbage collected, deleted rows in a table variable can consume a lot memory and degrade performance since read operations need to scan past the deleted rows. 
  
###  <a name="bkmk_MemoryForGrowth"></a> Memory for growth

The previous calculations estimate your memory needs for the table as it currently exists. In addition to this memory, you need to estimate the growth of the table and provide sufficient memory to accommodate that growth. For example, if you anticipate 10% growth then you need to multiple the previous results by 1.1 to get the total memory needed for your table.
