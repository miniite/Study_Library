---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution/columnstore_indexes_query_performance/01_Recommendations_for_improving_quer"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - query performance - Recommendations for improving query performance

[← overview](<_index.md>) · [Columnstore performance explained →](<02_Columnstore_performance_explained.md>) · section 1/4 of [Columnstore indexes - query performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Columnstore index query performance recommendations for achieving the fast query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are some recommendations for achieving the high-performance columnstore indexes are designed to provide.

### 1. Organize data to eliminate more rowgroups from a full table scan

- **Carefully choose insert order.** In common case in traditional data warehouse, the data is indeed inserted in time order and analytics is done in time dimension. For example, analyzing sales by quarter. For this kind of workload, the rowgroup elimination happens automatically. In SQL Server 2016 (13.x), you can find out number rowgroups skipped as part of query processing.

- **Use a rowstore clustered index.** If the common query predicate is on a column (for example, `C1`) unrelated to the insert order, create a rowstore clustered index on column `C1`. Then, drop the rowstore clustered index and create a clustered columnstore index. If you create the clustered columnstore index explicitly using `MAXDOP = 1`, the resulting clustered columnstore index is perfectly ordered on column `C1`. If you specify `MAXDOP = 8`, then you see overlap of values across eight rowgroups. For a nonclustered columnstore index (NCCI), if the table has a rowstore clustered index, the rows are already ordered by the clustered index key. In this case, the nonclustered columnstore index is also automatically ordered. A columnstore index doesn't inherently maintain the order of rows. As new rows are inserted or older rows are updated, you might need to repeat the process as the analytics query performance might deteriorate.

- **Implement table partitioning.** You can partition the columnstore index, then use partition elimination to reduce number of rowgroups to scan. For example, a fact table stores purchases made by customers. A common query pattern is to find quarterly purchases by `customer`. In this case, combine the insert order column with partitioning on `customer` column. Each partition contains rows for each `customer`, ordered upon insertion. Also, consider using table partitioning if there's a need to remove older data from the columnstore. Switching out and truncating partitions that aren't needed is an efficient strategy to delete data without generating fragmentation.

- **Avoid deleting large amounts of data**. Removing compressed rows from a rowgroup isn't a synchronous operation. It would be expensive to decompress a rowgroup, delete the row, and then recompress it. Therefore, when you delete data from compressed rowgroups these rowgroups are still scanned, even though they return fewer rows. If the number of deleted rows for several rowgroups is large enough to be merged into fewer rowgroups, reorganizing the columnstore increases the quality of the index and query performance improves. If your data deletion process usually empties entire rowgroups, consider using table partitioning. Switch out partitions that aren't needed anymore and truncate them, instead of deleting rows.

    > **Note**
    > Starting with SQL Server 2019 (15.x), the tuple-mover is helped by a background merge task. This task automatically compresses smaller OPEN delta rowgroups that have existed for some time, as determined by an internal threshold, or merges COMPRESSED rowgroups from where a large number of rows has been deleted. This improves the columnstore index quality over time.
    > If deleting large amounts of data from the columnstore index is required, consider splitting that operation into smaller delete batches over time. Batching allows the background merge task to handle the task of merging smaller rowgroups, and improves index quality. Then, there's no need to schedule index reorganization maintenance windows after data deletion.
    > For more information about columnstore terms and concepts, see [Columnstore indexes: overview](<../../Columnstore_Architecture/columnstore_indexes_overview/_index.md>).

### 2. Plan for enough memory to create columnstore indexes in parallel

Creating a columnstore index is by default a parallel operation unless memory is constrained. Creating the index in parallel requires more memory than creating the index serially. When there is ample memory, creating a columnstore index takes on the order of 1.5 times as long as building a B-tree on the same columns.

The memory required for creating a columnstore index depends on the number of columns, the number of string columns, the degree of parallelism (DOP), and the characteristics of the data. For example, if your table has fewer than one million rows, Database Engine uses only one thread to create the columnstore index.

If your table has more than one million rows, but Database Engine can't get a large enough memory grant to create the index using MAXDOP, Database Engine automatically decreases `MAXDOP` as needed. In some cases, DOP must be decreased to one in order to build the index under constrained memory in the available memory grant.

Since SQL Server 2016 (13.x), the query always operates in batch mode. In previous releases, batch execution is only used when DOP is greater than one.
