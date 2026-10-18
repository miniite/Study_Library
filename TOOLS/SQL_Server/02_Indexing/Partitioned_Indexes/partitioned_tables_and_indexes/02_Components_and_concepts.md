---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/partitioned_tables_and_indexes/02_Components_and_concepts"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partitioned tables and indexes - Components and concepts

[← Benefits of partitioning](<01_Benefits_of_partitioning.md>) · [Limitations →](<03_Limitations.md>) · section 2/5 of [Partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about table and index partitioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following terms are applicable to table and index partitioning.

### Partition function

A partition function is a database object that defines how the rows of a table or index are mapped to a set of partitions based on the values of a certain column, called a [partitioning column](#partitioning-column). Each value in the partitioning column is an input to the partitioning function, which returns a partition value.

The partition function defines the number of partitions and the partition boundaries that the table has. For example, given a table that contains sales order data, you might want to partition the table into 12 (monthly) partitions based on a **datetime** column such as a sales date.

A range type (either `LEFT` or `RIGHT`), specifies how the boundary values of the partition function are placed in the resulting partitions:

- A `LEFT` range specifies that the boundary value belongs to the left side of the boundary value interval when interval values are sorted by the database engine in ascending order from left to right. In other words, the highest bounding value is included within a partition.
- A `RIGHT` range specifies that the boundary value belongs to the right side of the boundary value interval when interval values are sorted by the database engine in ascending order from left to right. In other words, the lowest bounding value is included within a partition.

If `LEFT` or `RIGHT` isn't specified, the `LEFT` range type is the default.

For example, the following partition function partitions a table or index into 12 partitions, one for each month of a year's worth of values in a **datetime** column. A `RIGHT` range type is used, indicating that boundary values serve as the lower bounding values in each partition. `RIGHT` ranges are often simpler to work with when partitioning a table based on a column of **datetime**, **datetime2**, or **datetimeoffset** data types, as rows with a value of midnight are stored in the same partition as rows with the later values on the same day. Similarly, if using the data type of **date** and using partitions of a month or more, a `RIGHT` range keeps the first day of the month in the same partition as later days in that month. This aids in precise [Partition elimination](#partition-elimination) when querying an entire day's worth of data.

```sql
CREATE PARTITION FUNCTION [myDateRangePF1](DATETIME)
    AS RANGE RIGHT
    FOR VALUES ('2022-02-01', '2022-03-01', '2022-04-01',
                '2022-05-01', '2022-06-01', '2022-07-01',
                '2022-08-01', '2022-09-01', '2022-10-01',
                '2022-11-01', '2022-12-01');
```

The following table shows how a table or index that uses this partition function on partitioning column **datecol** is partitioned. February 1 is the first boundary point defined in the function. Because a `RIGHT` range type is used, February 1 is the lower boundary of partition 2.

| Partition | 1 | 2 | ... | 11 | 12 |
| --- | --- | --- | --- | --- | --- |
| **Values** | **datecol** \< `2022-02-01 12:00AM` | **datecol** >= `2022-02-01 12:00AM` AND **datecol** \< `2022-03-01 12:00AM` | | **datecol** >= `2022-11-01 12:00AM` AND **col1** \< `2022-12-01 12:00AM` | **datecol** >= `2022-12-01 12:00AM` |

For both `RANGE LEFT` and `RANGE RIGHT`, the leftmost partition has the minimum value of the data type as its lower limit, and the rightmost partition has the maximum value of the data type as its upper limit.

For more examples of partition functions using the `LEFT` and `RIGHT` range types, see [CREATE PARTITION FUNCTION](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-function-transact-sql).

### Partition scheme

A partition scheme is a database object that maps the partitions of a partition function to one filegroup or to multiple filegroups.

Find example syntax to create partition schemes in [CREATE PARTITION SCHEME](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-partition-scheme-transact-sql).

### Filegroups

There are two reasons to use a partition scheme with multiple filegroups:

- When using tiered storage, using multiple filegroups lets you assign specific partitions to specific storage tiers, for example to place older and less frequently accessed partitions on slower and less expensive storage.
- You can back up and restore each filegroup independently. This means that you can skip repeated backups of partitions that aren't changing, or shorten the restore time when only the data in some partitions needs to be restored.

All other partitioning benefits apply regardless of the number of filegroups used or partition placement on specific filegroups.

Managing files and filegroups for partitioned tables might add significant complexity to administrative tasks over time. If your backup and restore procedures don't benefit from the use of multiple filegroups, and if you don't use tiered storage, a single filegroup for all partitions is recommended. The same [Rules for designing files and filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-files-and-filegroups#rules-for-designing-files-and-filegroups) apply to partitioned objects as apply to nonpartitioned objects.

For more information about creating filegroups in SQL Server and Azure SQL Managed Instance, see [ALTER DATABASE (Transact-SQL) File and Filegroup Options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options).

### Partitioning column

The column of a table or index that is the input to a partition function. The following considerations apply when selecting a partitioning column:

- Computed columns that participate in a partition function must be explicitly created as `PERSISTED`.
  - Since only one column can be used as the partitioning column, in some cases the concatenation of multiple columns in a computed column might be useful.
- Columns of all data types that are valid for use as index key columns can be used as a partitioning column, except **timestamp**.
- Columns of large object (LOB) data types, such as **ntext**, **text**, **image**, **xml**, **varchar(max)**, **nvarchar(max)**, and **varbinary(max)** can't be specified.
- Columns using the CLR user-defined data types and alias data types can't be specified.

To partition a table or an index, specify the partition scheme and partitioning column in the [CREATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql), [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql), and [CREATE INDEX](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>) statements.

When creating a nonclustered index, if a partition scheme or a filegroup isn't specified and the table is partitioned, the index is placed in the same partition scheme, using the same partitioning column, as the underlying table. To change how an existing index is partitioned, use [CREATE INDEX](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>) with the `DROP_EXISTING` clause. This lets you partition a nonpartitioned index, make a partitioned index nonpartitioned, or change the partition scheme of the index.

### Aligned index

An index that is built on the same partition scheme as its corresponding table is called an aligned index. When a table and its nonclustered indexes are in alignment, the database engine can switch partitions in or out of the table quickly and efficiently while maintaining the partition structure of both the table and its indexes. An index doesn't have to participate in the same [partition function](#partition-function) to be aligned with its base table. However, the partition function of the index and the base table must be essentially the same, in that:

- The arguments of the partition functions have the same data type.
- They define the same number of partitions.
- They define the same boundary values for partitions.

#### Partitioning clustered indexes

When partitioning a clustered index, the clustering key must contain the partitioning column. When you partition a nonunique clustered index and the partitioning column isn't explicitly specified in the clustering key, the database engine adds the partitioning column by default to the list of clustered index keys. If the clustered index is unique, you must explicitly add the partitioning column to the clustered index key. For more information on clustered indexes and index architecture, see [Clustered Index Design Guidelines](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

#### Partitioning nonclustered indexes

When partitioning a unique nonclustered index, the index key must contain the partitioning column. When partitioning a nonunique, nonclustered index, the database engine adds the partitioning column by default as a nonkey (included) column of the index to make sure the index is aligned with the base table. The database engine doesn't add the partitioning column to the index if it's already present in the index. For more information on nonclustered indexes and index architecture, see [Nonclustered Index Design Guidelines](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

### Nonaligned index

A nonaligned index is partitioned differently from its corresponding table. That is, the index uses a partition function with a different definition of partition boundaries or uses a different partitioning column. Creating a nonaligned partitioned index might be useful in the following cases:

- The base table hasn't been partitioned.
- The index key is unique, doesn't contain the partitioning column of the table, and the uniqueness of the index must be preserved.
- You want to use collocated joins between a table and multiple other tables that are partitioned differently.

### Partition elimination

When the query predicate references the partitioning column, the database engine might be able to eliminate, or skip, some partitions while reading a partitioned table or index. This can improve query performance.

Learn more about partition elimination and related concepts in [Query Processing Enhancements on Partitioned Tables and Indexes](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>).
