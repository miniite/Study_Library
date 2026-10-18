---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/partitioned_tables_and_indexes/01_Benefits_of_partitioning"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partitioned tables and indexes - Benefits of partitioning

[← overview](<_index.md>) · [Components and concepts →](<02_Components_and_concepts.md>) · section 1/5 of [Partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about table and index partitioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Partitioning large tables or indexes can have the following manageability and performance benefits.

- You can transfer or access subsets of data quickly and efficiently, while maintaining the integrity of a data collection. For example, an operation such as loading data from an OLTP to an OLAP system takes only seconds, instead of the minutes and hours the operation takes when the data isn't partitioned.

- You can perform maintenance or data retention operations on one or more partitions more quickly. The operations are more efficient because they target only these data subsets, instead of the whole table. For example, you can choose to compress data in one or more partitions, rebuild one or more partitions of an index, or truncate data in a single partition. You might also switch individual partitions out of one table and into an archive table.

- You might improve query performance, based on the types of queries you frequently run. For example, the query optimizer can process equijoin queries between two or more partitioned tables faster when the partitioning columns are the same as the columns on which the tables are joined. For more information, see the section on [Queries](#queries).

- You might improve workload concurrency by enabling lock escalation at the partition level instead of at the table level. This can reduce lock contention on the table. To reduce lock contention by allowing lock escalation to the partition, set the `LOCK_ESCALATION` option of the `ALTER TABLE` statement to `AUTO`.
