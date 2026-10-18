---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/34_Query_processing_on_partitioned_ta"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Query processing on partitioned tables and indexes - Display partitioning information in query execution plans

[← Query processing on partitioned tables and indexes - New partition-aware seek operation](<33_Query_processing_on_partitioned_ta.md>) · [Query processing on partitioned tables and indexes - Best practices →](<35_Query_processing_on_partitioned_ta.md>) · section 34/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Examine the execution plans of queries on partitioned tables and indexes by using the T-SQL `SET` statements `SET SHOWPLAN_XML` or `SET STATISTICS XML`, or by using the graphical execution plan output in SSMS. For example, you can display the compile-time execution plan by selecting **Display Estimated Execution Plan** on the **Query Editor** toolbar and the run-time plan by selecting **Include Actual Execution Plan**.

By using these tools, you can find the following information:

- The operations such as scans, seeks, inserts, updates, merges, and deletes that access partitioned tables or indexes.
- The partitions accessed by the query. For example, run-time execution plans include the total count of partitions accessed and the ranges of contiguous partitions that are accessed.
- When a partition skip scan operation is used in a seek or scan operation to retrieve data from one or more partitions.

#### Partition information enhancements

The Database Engine provides enhanced partitioning information for both compile-time and run-time execution plans. Execution plans now provide the following information:

- An optional `Partitioned` attribute that indicates that an operator, such as a seek, scan, insert, update, merge, or delete, is performed on a partitioned table.
- A new `SeekPredicateNew` element with a `SeekKeys` subelement that includes `PartitionID` as the leading index key column and filter conditions that specify range seeks on `PartitionID`. The presence of two `SeekKeys` subelements indicates a partition skip scan on `PartitionID`.
- Summary information that provides a total count of the partitions accessed. This information is available only in run-time plans.

To demonstrate how this information is displayed in both the graphical execution plan output and the XML Showplan output, consider the following query on the partitioned table `fact_sales`. This query updates data in two partitions.

```sql
UPDATE fact_sales
    SET quantity = quantity - 2
WHERE date_id BETWEEN 20190802 AND 20190902;
```

The following illustration shows the properties of the `Clustered Index Seek` operator in the runtime execution plan for this query. To view the definition of the `fact_sales` table and the partition definition, see [Example](#example).

![Diagram of a clustered index seek.](<../../../_media/clustered_index_seek_small_328122.png>)

#### Partitioned attribute

When an operator such as an Index Seek is executed on a partitioned table or index, the `Partitioned` attribute appears in the compile-time and run-time plan, and is set to `True` (1). The attribute doesn't display when it's set to `False` (0).

The `Partitioned` attribute can appear in the following physical and logical operators:

- Table Scan
- Index Scan
- Index Seek
- Insert
- Update
- Delete
- Merge

As shown in the previous illustration, this attribute appears in the properties of the operator in which it's defined. In the XML Showplan output, this attribute appears as `Partitioned="1"` in the `RelOp` node of the operator in which it's defined.

#### New seek predicate

In XML Showplan output, the `SeekPredicateNew` element appears in the operator in which it's defined. It can contain up to two occurrences of the `SeekKeys` subelement. The first `SeekKeys` item specifies the first-level seek operation at the partition ID level of the logical index. That is, this seek operation determines the partitions that must be accessed to satisfy the conditions of the query. The second `SeekKeys` item specifies the second-level seek that occurs within each partition identified in the first-level seek.

#### Partition summary information

In run-time execution plans, partition summary information provides a count of the partitions accessed and the identity of the actual partitions accessed. You can use this information to verify that the correct partitions are accessed in the query and that all other partitions are eliminated from consideration.

The following information is provided: `Actual Partition Count`, and `Partitions Accessed`.

`Actual Partition Count` is the total number of partitions accessed by the query.

`Partitions Accessed`, in XML Showplan output, is the partition summary information that appears in the new `RuntimePartitionSummary` element in `RelOp` node of the operator in which it's defined. The following example shows the contents of the `RuntimePartitionSummary` element, indicating that two total partitions are accessed (partitions 2 and 3).

```xml
<RunTimePartitionSummary>
    <PartitionsAccessed PartitionCount="2" >
        <PartitionRange Start="2" End="3" />
    </PartitionsAccessed>
</RunTimePartitionSummary>
```

#### Display partition information by using other showplan methods

The Showplan methods `SHOWPLAN_ALL`, `SHOWPLAN_TEXT`, and `STATISTICS PROFILE` don't report the partition information described in this article, with the following exception. As part of the `SEEK` predicate, the partitions to be accessed are identified by a range predicate on the computed column representing the partition ID. The following example shows the `SEEK` predicate for a `Clustered Index Seek` operator. Partitions 2 and 3 are accessed, and the seek operator filters on the rows that meet the condition `date_id BETWEEN 20190802 AND 20190902`.

```output
|--Clustered Index Seek(OBJECT:([db_sales_test].[dbo].[fact_sales].[ci]),
        SEEK:([PtnId1000] >= (2) AND [PtnId1000] <= (3)
                AND [db_sales_test].[dbo].[fact_sales].[date_id] >= (20190802)
                AND [db_sales_test].[dbo].[fact_sales].[date_id] <= (20190902))
                ORDERED FORWARD)
```

#### Interpret execution plans for partitioned heaps

A partitioned heap is treated as a logical index on the partition ID. In an execution plan, partition elimination on a partitioned heap is represented as a `Table Scan` operator with a `SEEK` predicate on partition ID. The following example shows the Showplan information provided:

```output
|-- Table Scan (OBJECT: ([db].[dbo].[T]), SEEK: ([PtnId1001]=[Expr1011]) ORDERED FORWARD)
```

#### Interpret execution plans for collocated joins

Join collocation can occur when two tables are partitioned using the same or equivalent partitioning function and the partitioning columns from both sides of the join are specified in the join condition of the query. The Query Optimizer can generate a plan where the partitions of each table that have equal partition IDs are joined separately. Collocated joins can be faster than non-collocated joins because they can require less memory and processing time. The Query Optimizer chooses a non-collocated plan or a collocated plan based on cost estimates.

In a collocated plan, the `Nested Loops` join reads one or more joined table or index partitions from the inner side. The numbers within the `Constant Scan` operators represent the partition numbers.

When parallel plans for collocated joins are generated for partitioned tables or indexes, a Parallelism operator appears between the `Constant Scan` and the `Nested Loops` join operators. In this case, multiple worker threads on the outer side of the join each read and work on a different partition.

The following illustration demonstrates a parallel query plan for a collocated join.

![Diagram of a collocated join.](<../../../_media/collocated_join_7b2b25.png>)

#### Parallel query execution strategy for partitioned objects

The query processor uses a parallel execution strategy for queries that select from partitioned objects. As part of the execution strategy, the query processor determines the table partitions required for the query, and the proportion of worker threads to allocate to each partition. In most cases, the query processor allocates an equal or almost equal number of worker threads to each partition, and then executes the query in parallel across the partitions. The following paragraphs explain worker thread allocation in greater detail.

![Diagram of a worker thread, part 1.](<../../../_media/thread_part_1_694eff.png>)

If the number of worker threads is less than the number of partitions, the query processor assigns each worker thread to a different partition, initially leaving one or more partitions without an assigned worker thread. When a worker thread finishes executing on a partition, the query processor assigns it to the next partition until each partition is assigned a single worker thread. This assignment is the only case in which the query processor reallocates worker threads to other partitions.

Shows worker thread reassigned after it finishes. If the number of worker threads is equal to the number of partitions, the query processor assigns one worker thread to each partition. When a worker thread finishes, it isn't reallocated to another partition.

![Diagram of a worker thread, part 2.](<../../../_media/thread_part_2_5ed4a1.png>)

If the number of worker threads is greater than the number of partitions, the query processor allocates an equal number of worker threads to each partition. If the number of worker threads isn't an exact multiple of the number of partitions, the query processor allocates one extra worker thread to some partitions in order to use all of the available worker threads. If there's only one partition, all worker threads are assigned to that partition. In the following diagram, there are four partitions and 14 worker threads. Each partition has three worker threads assigned, and two partitions have an extra worker thread, for a total of 14 worker thread assignments. When a worker thread finishes, it isn't reassigned to another partition.

![Diagram of a worker thread, part 3.](<../../../_media/thread_part_3_f1c649.png>)

Although the previous examples suggest a straightforward way to allocate worker threads, the actual strategy is more complex and accounts for other variables that occur during query execution. For example, if the table is partitioned and has a clustered index on column `A` and a query has the predicate clause `WHERE A IN (13, 17, 25)`, the query processor allocates one or more worker threads to each of these three seek values (`A = 13`, `A = 17`, and `A = 25`) instead of each table partition. It's only necessary to execute the query in the partitions that contain these values, and if all of these seek predicates happen to be in the same table partition, all worker threads are assigned to the same table partition.

To take another example, suppose that the table has four partitions on column `A` with boundary points (10, 20, 30), an index on column `B`, and the query has a predicate clause `WHERE B IN (50, 100, 150)`. Because the table partitions are based on the values of `A`, the values of `B` can occur in any of the table partitions. Thus, the query processor seeks for each of the three values of `B` (50, 100, 150) in each of the four table partitions. The query processor assigns worker threads proportionately so that it can execute each of these 12 query scans in parallel.

| Table partitions based on column `A` | Seeks for column `B` in each table partition |
| --- | --- |
| Table Partition 1: `A < 10` | `B = 50`, `B = 100`, `B = 150` |
| Table Partition 2: `A >= 10 AND A < 20` | `B = 50`, `B = 100`, `B = 150` |
| Table Partition 3: `A >= 20 AND A < 30` | `B = 50`, `B = 100`, `B = 150` |
| Table Partition 4: `A >= 30` | `B = 50`, `B = 100`, `B = 150` |
