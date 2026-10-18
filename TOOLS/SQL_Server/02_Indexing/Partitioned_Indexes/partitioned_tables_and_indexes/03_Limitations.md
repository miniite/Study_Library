---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/partitioned_tables_and_indexes/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partitioned tables and indexes - Limitations

[← Components and concepts](<02_Components_and_concepts.md>) · [Performance guidelines →](<04_Performance_guidelines.md>) · section 3/5 of [Partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about table and index partitioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Prior to SQL Server 2016 (13.x) SP1, partitioned tables and indexes weren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

- Partitioned tables and indexes are available in all service tiers of Azure SQL Database, SQL database in Fabric, and Azure SQL Managed Instance.

  - In Azure SQL Database and SQL database in Fabric, all partitions must be placed on the `PRIMARY` filegroup because only the `PRIMARY` filegroup is provided.

- Table partitioning is available in dedicated SQL pools in Azure Synapse Analytics, with some syntax differences. Learn more in [Partitioning tables in dedicated SQL pool](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-tables-partition).

- The scope of a partition function and scheme is limited to the database in which they have been created. Within the database, partition functions reside in a separate namespace from other functions. Partition functions and partition schemes don't belong to a schema.

- If any rows in a partitioned table have NULLs in the partitioning column, these rows are placed on the left-most partition. However, if NULL is specified as the first boundary value and `RANGE RIGHT` is specified in the partition function definition, then the left-most partition remains empty, and NULLs are placed in the second partition.

- The database engine supports up to 15,000 partitions. In versions earlier than SQL Server 2012 (11.x), the number of partitions was limited to 1,000 by default.
