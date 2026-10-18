---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/03_General_index_design_guidelines_Qu"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - General index design guidelines - Query considerations

[← General index design guidelines - Database considerations](<02_General_index_design_guidelines_Da.md>) · [General index design guidelines - Column considerations →](<04_General_index_design_guidelines_Co.md>) · section 3/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you design an index, consider the following query guidelines:

<a id="sargable"></a>

- Create nonclustered indexes on the columns that are frequently used in [predicates](https://learn.microsoft.com/en-us/sql/t-sql/queries/predicates) and join expressions in queries. These are your *SARGable* columns. However, you should avoid adding unnecessary column to indexes. Adding too many index columns can adversely affect disk space and index update performance.

  The term *SARGable* in relational databases refers to a **S**earch **ARG**ument**able** predicate that can use an index to speed up the execution of the query. For more information, see [SQL Server and Azure SQL index architecture and design guide](<_index.md>).

  > **Tip**
  > Always make sure that the indexes you create are actually used by the query workload. Drop unused indexes.
  >
  > Index usage statistics are available in [sys.dm_db_index_usage_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-index-usage-stats-transact-sql) and [sys.dm_db_index_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-index-operational-stats-transact-sql).

- Covering indexes can improve query performance because all the data needed to meet the requirements of the query exists within the index itself. That is, only the index pages, and not the data pages of the table or clustered index, are required to retrieve the requested data; therefore, reducing overall disk I/O. For example, a query of columns `A` and `B` on a table that has a composite index created on columns `A`, `B`, and `C` can retrieve the specified data from the index alone.

  > **Note**
  > A *covering* index is a [nonclustered index](#nonclustered-index-architecture) that satisfies all data access by a query directly without accessing the base table.

  Such indexes have all the necessary *[SARGable](#sargable)* columns in the index key, and *non-SARGable* columns as [included](#use-included-columns-in-nonclustered-indexes) columns. This means that all the columns needed by the query, either in the `WHERE`, `JOIN`, and `GROUP BY` clauses, or in the `SELECT` or `UPDATE` clauses, are present in the index.

  There's potentially much less I/O to execute the query, if the index is narrow enough when compared to the rows and columns in the table itself, meaning it's a small subset of all columns.

  Consider covering indexes when retrieving a small portion of a large table, and where that small portion is defined by a fixed predicate.

  Avoid creating a covering index with too many columns because that diminishes its benefit while inflating database storage, I/O, and memory footprint.

- Write queries that insert or modify as many rows as possible in a single statement, instead of using multiple queries to update the same rows. This reduces the index update overhead.
