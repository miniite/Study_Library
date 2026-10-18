---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance/columnstore_indexes_data_loading_guidance/03_Use_a_staging_table_to_improve_per"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - data loading guidance - Use a staging table to improve performance

[← Plan bulk load sizes to minimize delta rowgroups](<02_Plan_bulk_load_sizes_to_minimize_d.md>) · [What is trickle insert? →](<04_What_is_trickle_insert.md>) · section 3/4 of [Columnstore indexes - data loading guidance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Data loading options and recommendations for loading data into a columnstore index by using the standard SQL bulk loading and trickle insert methods.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you're loading data only to stage it before running more transformations, loading the table to heap table is much faster than loading the data to a clustered columnstore table. In addition, loading data to a [temporary table][Temporary] will also load much faster than loading a table to permanent storage.

A common pattern for data load is to load the data into a staging table, do some transformation and then load it into the target table using the following command:

```sql
INSERT INTO [<columnstore index>]
SELECT col1 /* include actual list of columns in place of col1*/
FROM [<Staging Table>]
```

This command loads the data into the columnstore index in similar ways to **bcp** or bulk insert but in a single batch. If the number of rows in the staging table < 102400, the rows are loaded into a delta rowgroup otherwise the rows are directly loaded into compressed rowgroup. One key limitation was that this `INSERT` operation was single threaded. To load data in parallel, you could create multiple staging table or issue `INSERT`/`SELECT` with non-overlapping ranges of rows from the staging table. This limitation goes away with SQL Server 2016 (13.x). The following command loads the data from staging table in parallel but you must specify `TABLOCK`. You may find this contradictory to what was said earlier with bulkload but the key difference is the parallel data load from the staging table is executed under the same transaction.

```sql
INSERT INTO [<columnstore index>] WITH (TABLOCK)
SELECT col1 /* include actual list of columns in place of col1*/
FROM [<Staging Table>]
```

There are following optimizations available when loading into a clustered columnstore index from staging table:

- **Log optimization:** Reduced logging when the data is loaded into a compressed rowgroup.
- **Locking optimization:** When loading data into a compressed rowgroup, the `X` lock on rowgroup is acquired. However, when bulk loading into a delta rowgroup, an `X` lock is acquired for the rowgroup but Database Engine still acquires page and extent locks because the `X` rowgroup lock isn't a part of the lock hierarchy.

If you have one or more nonclustered indexes, there's no locking or logging optimization for the index itself, but the optimizations on the clustered columnstore index as described previously are still there.
