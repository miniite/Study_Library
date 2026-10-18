---
id: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/02_Duplicate_index_key_values"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Memory_Optimized_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Indexes on Memory-Optimized Tables - Duplicate index key values

[← Syntax for memory-optimized indexes](<01_Syntax_for_memory_optimized_indexe.md>) · [Comparing when to use each index type →](<03_Comparing_when_to_use_each_index_t.md>) · section 2/4 of [Indexes on Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how an index on a memory-optimized table differs from a traditional index on a disk-based table in SQL Server and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/indexes-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Duplicate values for an index key might reduce the performance of memory-optimized tables. Duplicates for the system to traverse entry chains for most index read and write operations. When a chain of duplicate entries exceeds 100 entries, the performance degradation can become measurable.

### Duplicate hash values

This problem is more visible in the case of hash indexes. Hash indexes suffer more due to the following considerations:

- The lower cost per operation for hash indexes.
- The interference of large duplicate chains with the hash collision chain.

To reduce duplication in an index, try the following adjustments:

- Use a nonclustered index.
- Add additional columns to the end of the index key, to reduce the number of duplicates.
  - For example, you could add columns that are also in the primary key.

For more information about hash collisions, see [Hash Indexes for Memory-Optimized Tables](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

### Example improvement

Here is an example of how to avoid any performance inefficiency in your index.

Consider a `Customers` table that has a primary key on `CustomerId`, and has an index on column `CustomerCategoryID`. Typically there will be many customers in a given category. Thus there will be many duplicate values for CustomerCategoryID inside a given key of the index.

In this scenario, the best practice is to use a nonclustered index on `(CustomerCategoryID, CustomerId)`. This index can be used for queries that use a predicate involving `CustomerCategoryID`, yet the index key does not contain duplication. Therefore, no inefficiencies in index maintenance are cause by either the duplicate CustomerCategoryID values, or by the extra column in the index.

The following query shows the average number of duplicate index key values for the index on `CustomerCategoryID` in table `Sales.Customers`, in the sample database [WideWorldImporters](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-what-is).

```sql
SELECT AVG(row_count) FROM
    (SELECT COUNT(*) AS row_count 
	    FROM Sales.Customers
	    GROUP BY CustomerCategoryID) a
```

To evaluate the average number of index key duplicates for your own table and index, replace `Sales.Customers` with your table name, and replace `CustomerCategoryID` with the list of index key columns.
