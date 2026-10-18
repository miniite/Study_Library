---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/get_started_with_columnstore_for_real_time_op/06_Performance_tip_3_Reducing_index_f"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/get-started-with-columnstore-for-real-time-operational-analytics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with columnstore indexes for real-time operational analytics - Performance tip #3: Reducing index fragmentation by keeping hot data in delta rowgroups

[← Performance tip #1: Use filtered indexes to improve query performance](<05_Performance_tip_1_Use_filtered_ind.md>) · [overview ↑](<_index.md>) · section 6/6 of [Get started with columnstore indexes for real-time operational analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Get started using columnstore indexes for real-time operational analytics, to run analytics and OLTP workloads on the same database tables at the same time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/get-started-with-columnstore-for-real-time-operational-analytics](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/get-started-with-columnstore-for-real-time-operational-analytics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables with columnstore index might get significantly fragmented (that is, deleted rows) if the workload updates/deletes rows that have been compressed. A fragmented columnstore index leads to inefficient utilization of memory/storage. Besides inefficient use of resources, it also negatively affects the analytics query performance because of extra I/O and the need to filter the deleted rows from the result set.

The deleted rows are not physically removed until you run index defragmentation with `REORGANIZE` command or rebuild the columnstore index on the entire table or the affected partition(s). Both index `REORGANIZE` and `REBUILD` are expensive operations taking resources away which otherwise could be used for the workload. Additionally, if rows compressed too early, it might need to be recompressed multiple times due to updates leading to wasted compression overhead.

You can minimize index fragmentation using `COMPRESSION_DELAY` option.

```sql
-- Create a sample table
CREATE TABLE t_colstor (
accountkey int not null,
accountdescription nvarchar (50) not null,
accounttype nvarchar(50),
accountCodeAlternatekey int
);

-- Creating nonclustered columnstore index with COMPRESSION_DELAY. 
-- The columnstore index will keep the rows in closed delta rowgroup 
-- for 100 minutes after it has been marked closed.
CREATE NONCLUSTERED COLUMNSTORE INDEX t_colstor_cci ON t_colstor
(accountkey, accountdescription, accounttype)
WITH (DATA_COMPRESSION = COLUMNSTORE, COMPRESSION_DELAY = 100);
```

For more information, see  [Blog: Compression delay](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/real-time-operational-analytics-compression-delay-option-for-nonclustered-columnstore-index-ncci).

Here are the recommended best practices:

- **Insert/Query workload:** If your workload is primarily inserting data and querying it, the default `COMPRESSION_DELAY` of 0 is the recommended option. The newly inserted rows will get compressed once 1 million rows have been inserted into a single delta rowgroup.
    Some examples of such workloads are a traditional DW workload or a select-stream analysis when you need to analyze the select pattern in a web application.

- **OLTP workload:** If the workload is DML heavy (that is, heavy mix of Update, Delete and Insert), you might see columnstore index fragmentation by examining the DMV `sys.dm_db_column_store_row_group_physical_stats`. If you see that > 10% rows are marked deleted in recently compressed rowgroups, you can use `COMPRESSION_DELAY` option to add time delay when rows become eligible for compression. For example, if for your workload, the newly inserted stays 'hot' (that is, gets updated multiple times) for say 60 minutes, you should choose `COMPRESSION_DELAY` to be 60.

The default value of `COMPRESSION_DELAY` option should work for most customers.

For advanced users, we recommend running the following query and collect % of deleted rows over the last seven days.

```sql
SELECT row_group_id,
       CAST(deleted_rows AS float)/CAST(total_rows AS float)*100 AS [% fragmented],
       created_time
FROM sys.dm_db_column_store_row_group_physical_stats
WHERE object_id = OBJECT_ID('FactOnlineSales2')
      AND state_desc = 'COMPRESSED'
      AND deleted_rows > 0
      AND created_time > DATEADD(day, -7, GETDATE())
ORDER BY created_time DESC;
```

If the number of deleted rows in compressed rowgroups > 20%, plateauing in older rowgroups with < 5% variation (referred to as cold rowgroups), then set `COMPRESSION_DELAY` = (youngest_rowgroup_created_time - current_time). This approach works best with a stable and relatively homogeneous workload.

## Related content

- [Columnstore indexes: overview](<../columnstore_indexes_overview/_index.md>)
- [Columnstore indexes - data loading guidance](<../../Loading_Updates_and_Maintenance/columnstore_indexes_data_loading_guidance/_index.md>)
- [Columnstore indexes - query performance](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/_index.md>)
- [Columnstore indexes in data warehousing](<../columnstore_indexes_data_warehouse.md>)
- [Optimize index maintenance to improve query performance and reduce resource consumption](<../../../Index_Maintenance/reorganize_and_rebuild_indexes/_index.md>)
