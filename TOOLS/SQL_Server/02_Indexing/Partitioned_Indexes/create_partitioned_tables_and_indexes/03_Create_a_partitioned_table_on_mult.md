---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/create_partitioned_tables_and_indexes/03_Create_a_partitioned_table_on_mult"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create partitioned tables and indexes - Create a partitioned table on multiple filegroups with Transact-SQL

[← Create a partitioned table on one filegroup using Transact-SQL](<02_Create_a_partitioned_table_on_one.md>) · [Partition a table with SSMS →](<04_Partition_a_table_with_SSMS.md>) · section 3/6 of [Create partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Create partitioned tables and indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow the steps in this section to create one or more filegroups, corresponding files, and a partitioned table using Transact-SQL in SSMS.

Both SQL Server and Azure SQL Managed Instance support creating filegroups and files. Azure SQL Managed Instance automatically configures the path for all database files added, so the `ALTER DATABASE ADD FILE` command in Azure SQL Managed Instance doesn't allow the `FILENAME` parameter. Azure SQL Database supports creating partitioned tables only in the `PRIMARY` filegroup. Find example code for Azure SQL Database in [Create a partitioned table on one filegroup using Transact-SQL](#create-a-partitioned-table-on-one-filegroup-using-transact-sql).

Run the following example against an empty database. The example:

- Adds four new filegroups to a database.
- Adds one file to each filegroup.
- Creates a [RANGE RIGHT partition function](<../partitioned_tables_and_indexes/02_Components_and_concepts.md#partition-function>) called `myRangePF1` with three boundary values that will partition a table into four partitions.
- Creates a partition scheme called `myRangePS1` that applies `myRangePF1` to the four new filegroups.
- Creates a partitioned table called `PartitionTable` that uses `myRangePS1` to partition `col1`.

1. In **Object Explorer**, connect to an instance of Database Engine.

1. On the Standard toolbar, select **New Query**.

1. This example creates a new database and uses it. It then creates new filegroups, a partition function, and a partition scheme. A new table is created with the partition scheme specified as the storage location. Copy and paste the following example into the query window.

    If you're using a managed instance, remove the `FILENAME` parameter and associated value from the `ALTER DATABASE ADD FILE` command. The managed instance determines the file path for you automatically.

    If you're using a SQL Server instance, customize the value for the `FILENAME` parameter to a location appropriate for your instance.

    If you wish to use an existing database, remove the `CREATE DATABASE` command and alter the `USE` statement to the appropriate database name.

    SELECT **Execute**.

    ```sql
    CREATE DATABASE PartitionTest;
    GO

    USE PartitionTest;
    GO

    ALTER DATABASE PartitionTest
    ADD FILEGROUP test1fg;
    GO
    ALTER DATABASE PartitionTest
    ADD FILEGROUP test2fg;
    GO
    ALTER DATABASE PartitionTest
    ADD FILEGROUP test3fg;
    GO
    ALTER DATABASE PartitionTest
    ADD FILEGROUP test4fg;

    ALTER DATABASE PartitionTest
    ADD FILE
    (
        NAME = partitiontest1,
        FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\partitiontest1.ndf',
        SIZE = 5MB,
        FILEGROWTH = 5MB
    )
    TO FILEGROUP test1fg;
    ALTER DATABASE PartitionTest
    ADD FILE
    (
        NAME = partitiontest2,
        FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\partitiontest2.ndf',
        SIZE = 5MB,
        FILEGROWTH = 5MB
    )
    TO FILEGROUP test2fg;
    GO
    ALTER DATABASE PartitionTest
    ADD FILE
    (
        NAME = partitiontest3,
        FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\partitiontest3.ndf',
        SIZE = 5MB,
        FILEGROWTH = 5MB
    )
    TO FILEGROUP test3fg;
    GO
    ALTER DATABASE PartitionTest
    ADD FILE
    (
        NAME = partitiontest4,
        FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\partitiontest4.ndf',
        SIZE = 5MB,
        FILEGROWTH = 5MB
    )
    TO FILEGROUP test4fg;
    GO

    CREATE PARTITION FUNCTION myRangePF1 (datetime2(0))
        AS RANGE RIGHT FOR VALUES ('2022-04-01', '2022-05-01', '2022-06-01') ;
    GO

    CREATE PARTITION SCHEME myRangePS1
        AS PARTITION myRangePF1
        TO (test1fg, test2fg, test3fg, test4fg) ;
    GO

    CREATE TABLE PartitionTable (col1 datetime2(0) PRIMARY KEY, col2 char(10))
        ON myRangePS1 (col1) ;
    GO
    ```
