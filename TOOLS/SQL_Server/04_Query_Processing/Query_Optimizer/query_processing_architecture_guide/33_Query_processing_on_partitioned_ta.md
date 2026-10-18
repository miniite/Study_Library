---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/33_Query_processing_on_partitioned_ta"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Query processing on partitioned tables and indexes - New partition-aware seek operation

[← Query processing on partitioned tables and indexes](<32_Query_processing_on_partitioned_ta.md>) · [Query processing on partitioned tables and indexes - Display partitioning information in query execution plans →](<34_Query_processing_on_partitioned_ta.md>) · section 33/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 33/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the Database Engine, the query processor internally sees a partitioned table as a multicolumn index with `PartitionID` as the leading column. `PartitionID` is a hidden computed column used internally to represent the `ID` of the partition containing a specific row. For example, assume the table `T`, defined as `T(a, b, c)`, is partitioned on column `a`, and has a clustered index on column `b`. This partitioned table is treated as a nonpartitioned table with the schema `T(PartitionID, a, b, c)` and a clustered index on the composite key `(PartitionID, b)`. This representation enables the Query Optimizer to perform seek operations based on `PartitionID` on any partitioned table or index.

Partition elimination is now done in this seek operation.

In addition, the Query Optimizer is extended so that a seek or scan operation with one condition can be done on `PartitionID` (as the logical leading column) and possibly other index key columns. The query processor then performs a second-level seek, with a different condition, on one or more additional columns, for each distinct value that meets the qualification for the first-level seek operation. This operation, called a *partition skip scan*, allows the Query Optimizer to perform a seek or scan operation based on one condition to determine the partitions to access, and a second-level index seek operation within that operator to return rows from these partitions that meet a different condition. For example, consider the following query.

```sql
SELECT *
FROM T
WHERE a < 10
      AND b = 2;
```

For this example, assume that table `T`, defined as `T(a, b, c)`, is partitioned on column `a`, and has a clustered index on column `b`. The following partition function defines the partition boundaries for table `T`:

```sql
CREATE PARTITION FUNCTION myRangePF1(INT)
    AS RANGE LEFT
    FOR VALUES (3, 7, 10);
```

To solve the query, the query processor performs a first-level seek operation to find every partition that contains rows that meet the condition `T.a < 10`. This operation identifies the partitions to access. Within each partition identified, the processor then performs a second-level seek into the clustered index on column `b` to find the rows that meet the condition `T.b = 2` and `T.a < 10`.

The following illustration is a logical representation of the partition skip scan operation. It shows table `T` with data in columns `a` and `b`. The partitions are numbered 1 through 4 with the partition boundaries shown by dashed vertical lines. A first-level seek operation to the partitions (not shown in the illustration) determines that partitions 1, 2, and 3 meet the seek condition implied by the partitioning defined for the table and the predicate on column `a` (`T.a < 10`). The path traversed by the second-level seek is illustrated by the curved line. Essentially, the operation seeks into each of these partitions for rows that meet the condition `b = 2`. The total cost of the operation is the same as that of three separate index seeks.

![Diagram showing how a partition skip scan works.](<../../../_media/skip_scan_05078f.png>)
