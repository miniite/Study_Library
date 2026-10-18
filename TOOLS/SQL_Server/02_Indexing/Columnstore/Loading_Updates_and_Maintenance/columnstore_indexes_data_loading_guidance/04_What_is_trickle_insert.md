---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance/columnstore_indexes_data_loading_guidance/04_What_is_trickle_insert"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - data loading guidance - What is trickle insert?

[← Use a staging table to improve performance](<03_Use_a_staging_table_to_improve_per.md>) · [overview ↑](<_index.md>) · section 4/4 of [Columnstore indexes - data loading guidance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Data loading options and recommendations for loading data into a columnstore index by using the standard SQL bulk loading and trickle insert methods.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Trickle insert* refers to the way individual rows move into the columnstore index. Trickle inserts use the [INSERT INTO](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql) statement. With trickle insert, all of the rows go to the deltastore. This is useful for small numbers of rows, but not practical for large loads.

```sql
INSERT INTO [<table-name>] VALUES ('some value' /*replace with actual set of values*/)
```

> **Note**
> Concurrent threads using INSERT INTO to insert values into a clustered columnstore index can insert rows into the same deltastore rowgroup.

Once the rowgroup contains 1,048,576 rows, the delta rowgroup us marked closed but it's still available for queries and update/delete operations, but the newly inserted rows go into an existing or newly created deltastore rowgroup. There's a background thread called *tuple mover (TM)* that compresses the closed delta rowgroups periodically every 5 minutes or so. You can explicitly invoke the following command to compress the closed delta rowgroup.

```sql
ALTER INDEX [<index-name>] on [<table-name>] REORGANIZE
```

If you want to force a delta rowgroup closed and compressed, you can execute the following command. You may want run this command if you're done loading the rows and don't expect any new rows. By explicitly closing and compressing the delta rowgroup, you can save storage further and improve the analytics query performance. A best practice is to invoke this command if you don't expect new rows to be inserted.

```sql
ALTER INDEX [<index-name>] on [<table-name>] REORGANIZE with (COMPRESS_ALL_ROW_GROUPS = ON)
```

## How loading into a partitioned table works

For partitioned data, the Database Engine first assigns each row to a partition, and then performs columnstore operations on the data within the partition. Each partition has its own rowgroups and at least one delta rowgroup.

## Related content

- [Data Loading performance considerations with clustered columnstore indexes](https://techcommunity.microsoft.com/t5/DataCAT/Data-Loading-performance-considerations-with-Clustered/ba-p/305223)
