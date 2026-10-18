---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/create_partitioned_tables_and_indexes/02_Create_a_partitioned_table_on_one"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create partitioned tables and indexes - Create a partitioned table on one filegroup using Transact-SQL

[← Permissions](<01_Permissions.md>) · [Create a partitioned table on multiple filegroups with Transact-SQL →](<03_Create_a_partitioned_table_on_mult.md>) · section 2/6 of [Create partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Create partitioned tables and indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you don't need to independently perform backup and restore operations on filegroups, partitioning a table using a single filegroup simplifies management of the partitioned table over time.

This example is suitable for Azure SQL Database and SQL database in Fabric, which don't support adding files and filegroups. In SQL Server and Azure SQL Managed Instance, you might wish to specify a user-created filegroup, depending on your filegroup and file management practices.

The example steps through creating a partitioned table in SQL Server Management Studio (SSMS) using Transact-SQL and assigns all partitions to the `PRIMARY` filegroup. The example:

- Creates a [RANGE RIGHT partition function](<../partitioned_tables_and_indexes/02_Components_and_concepts.md#partition-function>) named `myRangePF1` with three boundary values using the [datetime2](https://learn.microsoft.com/en-us/sql/t-sql/data-types/datetime2-transact-sql) data type. Three boundary values will result in a partitioned table with four partitions.
- Creates a partition scheme named `myRangePS1` that uses the `ALL TO` syntax to assign all partitions in the `myRangePF1` partition function to the `PRIMARY` filegroup.
- Creates a table named `PartitionTable` on the `myRangePS1` partition scheme, specifying a column named `col1` as the partitioning column.

1. In **Object Explorer**, connect to an instance of Database Engine.

1. On the Standard bar, select **New Query**.

1. Copy and paste the following example into the query window and select **Execute**. This example creates a partition function and a partition scheme. A new table is created with the partition scheme specified as the storage location.

```sql
CREATE PARTITION FUNCTION myRangePF1 (datetime2(0))
    AS RANGE RIGHT FOR VALUES ('2022-04-01', '2022-05-01', '2022-06-01') ;
GO

CREATE PARTITION SCHEME myRangePS1
    AS PARTITION myRangePF1
    ALL TO ('PRIMARY') ;
GO

CREATE TABLE dbo.PartitionTable (col1 datetime2(0) PRIMARY KEY, col2 char(10))
    ON myRangePS1 (col1) ;
GO
```
