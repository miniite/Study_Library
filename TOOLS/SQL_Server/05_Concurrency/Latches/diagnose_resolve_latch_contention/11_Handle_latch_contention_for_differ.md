---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/11_Handle_latch_contention_for_differ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Handle latch contention for different table patterns

[← SQL Server latch contention scenarios](<10_SQL_Server_latch_contention_scenar.md>) · [Summary of techniques used to address latch contention →](<12_Summary_of_techniques_used_to_addr.md>) · section 11/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections describe techniques that can be used to address or work around performance issues related to excessive latch contention.

### Use a non-sequential leading index key

One method for handling latch contention is to replace a sequential index key with a non-sequential key to evenly distribute inserts across an index range.

Typically this is done by having a leading column in the index that distributes the workload proportionally. There are a couple of options here:

#### Option: Use a column within the table to distribute values across the index key range

Evaluate your workload for a natural value that can be used to distribute inserts across the key range. For example, consider an ATM banking scenario where `ATM_ID` might be a good candidate to distribute inserts into a transaction table for withdrawals since one customer can only use one ATM at a time. Similarly in a point of sales system, perhaps `Checkout_ID` or a Store ID would be a natural value that could be used to distribute inserts across a key range. This technique requires creating a composite index key with the leading key column being either the value of the column identified or some hash of that value combined with one or more extra columns to provide uniqueness. In most cases, a hash of the value works best, because too many distinct values result in poor physical organization. For example, in a point of sales system, a hash can be created from the Store ID that is some modulo, which aligns with the number of CPU cores. This technique would result in a relatively small number of ranges within the table however it would be enough to distribute inserts in such a way to avoid latch contention. The following image illustrates this technique.

![Screenshot of inserts after applying non-sequential index.](<../../../_media/image14_176a16.png>)

> **Important**
> This pattern contradicts traditional indexing best practices. While this technique helps ensure uniform distribution of inserts across the B-tree, it might also necessitate a schema change at the application level. In addition, this pattern might negatively affect performance of queries that require range scans that utilize the clustered index. Some analysis of the workload patterns is required to determine if this design approach works well. This pattern should be implemented if you're able to sacrifice some sequential scan performance to gain insert throughput and scale.

This pattern was implemented during a performance lab engagement and resolved latch contention on a system with 32 physical CPU cores. The table was used to store the closing balance at the end of a transaction; each business transaction performed a single insert into the table.

**Original table definition**

When using the original table definition, excessive latch contention was observed to occur on the clustered index pk_table1:

```sql
CREATE TABLE table1
(
    TransactionID BIGINT NOT NULL,
    UserID INT NOT NULL,
    SomeInt INT NOT NULL
);
GO

ALTER TABLE table1
    ADD CONSTRAINT pk_table1 PRIMARY KEY CLUSTERED (TransactionID, UserID);
GO
```

> **Note**
> The object names in the table definition have been changed from their original values.

**Reordered index definition**

Reordering the key columns of the index with `UserID` as the leading column in the primary key provided an almost random distribution of inserts across the pages. The resulting distribution wasn't 100% random since not all users are online at the same time, but the distribution was random enough to alleviate excessive latch contention. One caveat of reordering the index definition is that any select queries against this table must be modified to use both `UserID` and `TransactionID` as equality predicates.

> **Important**
> Ensure that you thoroughly test any changes in a test environment before running in a production environment.

```sql
CREATE TABLE table1
(
    TransactionID BIGINT NOT NULL,
    UserID INT NOT NULL,
    SomeInt INT NOT NULL
);
GO

ALTER TABLE table1
    ADD CONSTRAINT pk_table1 PRIMARY KEY CLUSTERED (UserID, TransactionID);
GO
```

**Using a hash value as the leading column in primary key**

The following table definition can be used to generate a modulo that aligns to the number of CPUs, `HashValue` is generated using the sequentially increasing value `TransactionID` to ensure a uniform distribution across the B-Tree:

```sql
CREATE TABLE table1
(
    TransactionID BIGINT NOT NULL,
    UserID INT NOT NULL,
    SomeInt INT NOT NULL
);
GO

-- Consider using bulk loading techniques to speed it up
ALTER TABLE table1
    ADD [HashValue] AS (CONVERT (TINYINT, ABS([TransactionID]) % (32))) PERSISTED NOT NULL;

ALTER TABLE table1
    ADD CONSTRAINT pk_table1 PRIMARY KEY CLUSTERED (HashValue, TransactionID, UserID);
GO
```

#### Option: Use a GUID as the leading key column of the index

If there's no natural separator, then a GUID column can be used as a leading key column of the index to ensure uniform distribution of inserts. While using the GUID as the leading column in the index key approach enables use of partitioning for other features, this technique can also introduce potential downsides of more page-splits, poor physical organization and low page densities.

> **Note**
> The use of GUIDs as leading key columns of indexes is a highly debated subject. An in-depth discussion of the pros and cons of this method falls outside the scope of this article.

### Use hash partitioning with a computed column

Table partitioning within SQL Server can be used to mitigate excessive latch contention. Creating a hash partitioning scheme with a computed column on a partitioned table is a common approach that can be accomplished with these steps:

1. Create a new filegroup or use an existing filegroup to hold the partitions.

1. If using a new filegroup, equally balance individual files over the LUN, taking care to use an optimal layout. If the access pattern involves a high rate of inserts, make sure to create the same number of files as there are physical CPU cores on the SQL Server computer.

1. Use the `CREATE PARTITION FUNCTION` command to partition the tables into *X* partitions, where *X* is the number of physical CPU cores on the SQL Server computer. (at least up to 32 partitions)

   > **Note**
   > A 1:1 alignment of the number of partitions to the number of CPU cores isn't always necessary. In many cases, this can be some value less than the number of CPU cores. Having more partitions can result in more overhead for queries that have to search all partitions, and in these cases fewer partitions can help. In SQLCAT testing on 64 and 128 logical CPU systems with real customer workloads 32 partitions has been sufficient to resolve excessive latch contention and reach scale targets. Ultimately the ideal number of partitions should be determined through testing.

1. Use the `CREATE PARTITION SCHEME` command:

   - Bind the partition function to the filegroups.
   - Add a hash column of type tinyint or smallint to the table.
   - Calculate a good hash distribution. For example, use `HASHBYTES` with modulo or `BINARY_CHECKSUM`.

The following sample script can be customized for purposes of your implementation:

```sql
--Create the partition scheme and function, align this to the number of CPU cores 1:1 up to 32 core computer
-- so for below this is aligned to 16 core system
CREATE PARTITION FUNCTION [pf_hash16](TINYINT)
    AS RANGE LEFT
    FOR VALUES (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15);

CREATE PARTITION SCHEME [ps_hash16]
    AS PARTITION [pf_hash16]
    ALL TO ([ALL_DATA]);
-- Add the computed column to the existing table (this is an OFFLINE operation)

-- Consider using bulk loading techniques to speed it up
ALTER TABLE [dbo].[latch_contention_table]
    ADD [HashValue] AS (CONVERT (TINYINT, ABS(BINARY_CHECKSUM([hash_col]) % (16)), (0))) PERSISTED NOT NULL;

--Create the index on the new partitioning scheme
CREATE UNIQUE CLUSTERED INDEX [IX_Transaction_ID]
    ON [dbo].[latch_contention_table]([T_ID] ASC, [HashValue])
    ON ps_hash16 (HashValue);
```

This script can be used to hash partition a table that is experiencing problems caused by [Last page/trailing page insert contention](#last-pagetrailing-page-insert-contention). This technique moves contention from the last page by partitioning the table and distributing inserts across table partitions with a hash value modulus operation.

#### What hash partitioning with a computed column does

As the following diagram illustrates, this technique moves the contention from the last page by rebuilding the index on the hash function and creating the same number of partitions as there are physical CPU cores on the SQL Server computer. The inserts are still going into the end of the logical range (a sequentially increasing value) but the hash value modulus operation ensures that the inserts are split across the different B-trees, which alleviates the bottleneck. This is illustrated in the following diagrams:

![Diagram of page latch contention from last page insert.](<../../../_media/image16_2b14d0.png>)

![Diagram of page latch contention resolved with partitioning.](<../../../_media/image17_18271e.png>)

#### Trade-offs when using hash partitioning

While hash partitioning can eliminate contention on inserts, there are several trade-offs to consider when deciding whether or not to use this technique:

- Select queries in most cases need to be modified to include the hash partition in the predicate and lead to a query plan that provides no partition elimination when these queries are issued. The following screenshot shows a bad plan with no partition elimination after hash partitioning has been implemented.

  ![Screenshot of query plan without partition elimination.](<../../../_media/image18_b2ad25.png>)

- It eliminates the possibility of partition elimination on certain other queries, such as range-based reports.

- When joining a hash partitioned table to another table, to achieve partition elimination the second table needs to be hash partitioned on the same key and the hash key should be part of the join criteria.

- Hash partitioning prevents the use of partitioning for other management features such as sliding window archiving and partition switch functionality.

Hash partitioning is an effective strategy for mitigating excessive latch contention as it does increase overall system throughput by alleviating contention on inserts. Because there are some trade-offs involved, it might not be the optimal solution for some access patterns.
