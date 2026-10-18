---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/06_General_index_design_guidelines_In"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - General index design guidelines - Index placement on filegroups or partitions schemes

[← General index design guidelines - Index characteristics](<05_General_index_design_guidelines_In.md>) · [General index design guidelines - Index sort order design guidelines →](<07_General_index_design_guidelines_In.md>) · section 6/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As you develop your index design strategy, you should consider the placement of the indexes on the filegroups associated with the database.

By default, indexes are stored in the same filegroup as the base table (clustered index or heap) on which the index is created. Other configurations are possible, including:

- Create nonclustered indexes on a filegroup other than the filegroup of the base table.

- Partition clustered and nonclustered indexes to span multiple filegroups.

For nonpartitioned tables, the simplest approach is usually the best: create all tables on the same filegroup, and add as many data files to the filegroup as necessary to utilize all available physical storage.

More advanced index placement approaches can be considered when tiered storage is available. For example, you could create a filegroup for frequently accessed tables with files on faster disks, and a filegroup for archive tables on slower disks.

You can move a table with a clustered index from one filegroup to another by dropping the clustered index and specifying a new filegroup or partition scheme in the `MOVE TO` clause of the `DROP INDEX` statement or by using the `CREATE INDEX` statement with the `DROP_EXISTING` clause.

#### Partitioned indexes

You can also consider partitioning disk-based heaps, clustered, and nonclustered indexes across multiple filegroups. Partitioned indexes are partitioned horizontally (by row), based on a partition function. The partition function defines how each row is mapped to a partition based on the values of a certain column you designate, called the partitioning column. A partition scheme specifies the mapping of a set of partitions to a filegroup.

Partitioning an index can provide the following benefits:

- Make large databases more manageable. OLAP systems, for example, can implement partition-aware ETL that greatly simplifies adding and removing data in bulk.

- Make certain types of queries, such as long-running analytical queries, run faster. When queries use a partitioned index, the Database Engine can process multiple partitions at the same time and skip (eliminate) partitions that aren't needed by the query.

> **Warning**
> Partitioning rarely improves query performance in OLTP systems, but it can introduce a significant overhead if a transactional query must access many partitions.

For more information, see [Partitioned tables and indexes](<../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).
