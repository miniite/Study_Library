---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/create_partitioned_tables_and_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create partitioned tables and indexes

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes)

<!-- explainer:start -->
> **From Microsoft Learn** - Create partitioned tables and indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can create a [partitioned table or index](<../partitioned_tables_and_indexes/_index.md>) by using SQL Server Management Studio or Transact-SQL. The data in partitioned tables and indexes is horizontally divided into units that can be spread across more than one filegroup in a database, or stored in a single filegroup. Partitioning can make large tables and indexes more manageable and scalable.

Creating a partitioned table or index typically happens in three or four parts:

1. Optionally [create a filegroup](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options) or filegroups and corresponding data files that will hold the partitions specified by the partition scheme. The main reason to place partitions on multiple filegroups is to ensure you can independently perform backup and restore operations on filegroups. If this isn't required, you might choose to assign all partitions to a single filegroup, using either an existing filegroup, such as `PRIMARY`, or a new filegroup with related data files. In nearly all scenarios, you'll achieve all [benefits of partitioning](<../partitioned_tables_and_indexes/01_Benefits_of_partitioning.md#benefits-of-partitioning>) whether or not you use multiple filegroups.

1. Create a [partition function](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-function-transact-sql) that maps the rows of a table or index into partitions based on the values of a specified column. You can use a single partition function to partition multiple objects.

1. Create a [partition scheme](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-scheme-transact-sql) that maps the partitions of a partitioned table or index to one filegroup or to multiple filegroups. You can use a single partition scheme to partition multiple objects.

1. Create or alter a table or index and specify the partition scheme as the storage location, along with the column that will serve as the partitioning column.

- Partitioning is fully supported in Azure SQL Database and SQL database in Fabric. All partitions must be placed on the `PRIMARY` filegroup because only the `PRIMARY` filegroup is provided in Azure SQL Database and SQL database in Fabric.
- Table partitioning is available in dedicated SQL pools in Azure Synapse Analytics, with some syntax differences. For more information, see [Partitioning tables in dedicated SQL pool](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-tables-partition).

## Sections (read in order)

1. [Permissions](<01_Permissions.md>)
2. [Create a partitioned table on one filegroup using Transact-SQL](<02_Create_a_partitioned_table_on_one.md>)
3. [Create a partitioned table on multiple filegroups with Transact-SQL](<03_Create_a_partitioned_table_on_mult.md>)
4. [Partition a table with SSMS](<04_Partition_a_table_with_SSMS.md>)
5. [Query metadata of partitioned tables and indexes](<05_Query_metadata_of_partitioned_tabl.md>)
6. [Related content](<06_Related_content.md>)
