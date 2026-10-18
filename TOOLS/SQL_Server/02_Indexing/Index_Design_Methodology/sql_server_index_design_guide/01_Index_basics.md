---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/01_Index_basics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Index basics

[← overview](<_index.md>) · [General index design guidelines - Database considerations →](<02_General_index_design_guidelines_Da.md>) · section 1/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Think about a regular book: at the end of the book, there's an index that helps to quickly locate information within the book. The index is a sorted list of keywords and next to each keyword is a set of page numbers pointing to the pages where each keyword can be found.

A rowstore index is similar: it's an ordered list of values and for each value there are pointers to the data [pages](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>) where these values are located. The index itself is also stored on pages, referred to as *index pages*. In a regular book, if the index spans multiple pages and you have to find pointers to all the pages that contain the word `SQL` for example, you would have to leaf through from the start of the index until you locate the index page that contains the keyword `SQL`. From there, you follow the pointers to all the book pages. This could be optimized further if at the very beginning of the index, you create a single page that contains an alphabetical list of where each letter can be found. For example: "A through D - page 121", "E through G - page 122" and so on. This extra page would eliminate the step of leafing through the index to find the starting place. Such a page doesn't exist in regular books, but it does exist in a rowstore index. This single page is referred to as the root page of the index. The root page is the starting page of the tree structure used by an index. Following the tree analogy, the end pages that contain pointers to the actual data are referred to as "leaf pages" of the tree.

An index is an on-disk or in-memory structure associated with a table or view that speeds retrieval of rows from the table or view. A rowstore index contains keys built from the values in one or more columns in the table or view. For rowstore indexes, these keys are stored in a tree structure (B+ tree) that enables the Database Engine to find the rows associated with the key values quickly and efficiently.

A rowstore index stores data logically organized as a table with rows and columns, and physically stored in a row-wise data format called *rowstore*<sup>1</sup>. There's an alternative way to store data column-wise, called *[columnstore](#columnstore-index-architecture)*.

The design of the right indexes for a database and its workload is a complex balancing act between query speed, index update cost, and storage cost. Narrow disk-based rowstore indexes, or indexes with few columns in the index key, require less storage space and a smaller update overhead. Wide indexes, on the other hand, might improve more queries. You might have to experiment with several different designs before finding the most efficient set of indexes. As the application evolves, indexes might need to change to maintain optimal performance. Indexes can be added, modified, and removed without affecting the database schema or application design. Therefore, you shouldn't hesitate to experiment with different indexes.

The query optimizer in the Database Engine usually chooses the most effective indexes to execute a query. To see which indexes the query optimizer uses for a specific query, in SQL Server Management Studio, on the **Query** menu, select **Display Estimated Execution Plan** or **Include Actual Execution Plan**.

Don't always equate index usage with good performance, and good performance with efficient index use. If using an index always helped produce the best performance, the job of the query optimizer would be simple. In reality, an incorrect index choice can cause less than optimal performance. Therefore, the task of the query optimizer is to select an index, or a combination of indexes, only when it improves performance, and to avoid indexed retrieval when it hinders performance.

A common design mistake is to create many indexes speculatively to "give the optimizer choices". The resulting overindexing slows down data modifications and can cause concurrency problems.

<sup>1</sup> Rowstore has been the traditional way to store relational table data. *Rowstore* refers to a table where the underlying data storage format is a heap, a B+ tree ([clustered index](#clustered-index-architecture)), or a memory-optimized table. *Disk-based rowstore* excludes memory-optimized tables.

### Index design tasks

The following tasks make up our recommended strategy for designing indexes:

1. **Understand the characteristics of the database and the application**.

   For example, in an online transaction processing (OLTP) database with frequent data modifications that must sustain a high throughput, a few narrow rowstore indexes targeted for the most critical queries would be a good initial index design. For extremely high throughput, consider memory-optimized tables and indexes, which provide a lock and latch-free design. For more information, see [Memory-optimized nonclustered index design guidelines](#memory-optimized-nonclustered-index-design-guidelines) and [Hash index design guidelines](#memory-optimized-hash-index-design-guidelines) in this guide.

   Conversely, for an analytics or data warehousing (OLAP) database that must process very large data sets quickly, using clustered columnstore indexes would be especially appropriate. For more information, see [Columnstore indexes: overview](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>) or [Columnstore index architecture](#columnstore-index-architecture) in this guide.

1. **Understand the characteristics of the most frequently used queries**.

   For example, knowing that a frequently used query joins two or more tables helps you determine the set of indexes for these tables.

1. **Understand the data distribution in the columns used in the query predicates**.

   For example, an index might be useful for columns with many distinct data values, but less so for columns with many duplicate values. For columns with many NULLs or those that have well-defined subsets of data, you can use a filtered index. For more information, see [Filtered index design guidelines](#filtered-index-design-guidelines) in this guide.

1. **Determine which index options can enhance performance**.

   For example, creating a clustered index on an existing large table could benefit from the `ONLINE` index option. The `ONLINE` option allows for concurrent activity on the underlying data to continue while the index is being created or rebuilt. Using row or page [data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression) can improve performance by reducing the I/O and memory footprint of the index. For more information, see [CREATE INDEX](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>).

1. **Examine existing indexes on the table to prevent creating duplicate or very similar indexes**.

   It's often better to modify an existing index than to create a new but mostly duplicate index. For example, consider adding one or two extra included columns to an existing index, instead of creating a new index with these columns. This is particularly relevant when you [tune nonclustered indexes with missing index suggestions](<../tune_nonclustered_missing_index_suggestions/_index.md>), or if you use the [Database Engine Tuning Advisor](<../../../04_Query_Processing/Database_Engine_Tuning_Advisor/database_engine_tuning_advisor/_index.md>), where you might be offered similar variations of indexes on the same table and columns.

<a id="General_Design"></a>
