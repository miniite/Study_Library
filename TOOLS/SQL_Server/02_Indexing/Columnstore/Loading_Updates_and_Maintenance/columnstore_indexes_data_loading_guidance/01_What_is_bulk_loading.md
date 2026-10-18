---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance/columnstore_indexes_data_loading_guidance/01_What_is_bulk_loading"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - data loading guidance - What is bulk loading?

[← overview](<_index.md>) · [Plan bulk load sizes to minimize delta rowgroups →](<02_Plan_bulk_load_sizes_to_minimize_d.md>) · section 1/4 of [Columnstore indexes - data loading guidance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Data loading options and recommendations for loading data into a columnstore index by using the standard SQL bulk loading and trickle insert methods.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Bulk loading* refers to the way large numbers of rows are added to a data store. It's the most performant way to move data into a columnstore index because it operates on batches of rows. Bulk loading fills rowgroups to maximum capacity and compresses them directly into the columnstore. Only rows at the end of a load that don't meet the minimum of 102,400 rows per rowgroup go to the deltastore.

To perform a bulk load, you can use [bcp Utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility), [Integration Services](https://learn.microsoft.com/en-us/sql/integration-services/sql-server-integration-services), or select rows from a staging table.

![Screenshot showing loading into a clustered columnstore index.](<../../../../_media/sql_server_pdw_columnstore_load_process_a40231.png>)

As the diagram suggests, a bulk load:

- Doesn't presort the data. Data is inserted into rowgroups in the order it's received.
- If the batch size is >= 102400, the rows are directly loaded into the compressed rowgroups. You should choose a batch size >=102400 for efficient bulk import, because you can avoid moving data rows to delta rowgroups before the rows are eventually moved to compressed rowgroups by a background thread, tuple mover (TM).
- If the batch size < 102,400 or if the remaining rows are < 102,400, the rows are loaded into delta rowgroups.

> **Note**
> On a rowstore table with a nonclustered columnstore index data, SQL Server always inserts data into the base table. The data is never inserted directly into the columnstore index.

Bulk loading has these built-in performance optimizations:

- **Parallel loads:** You can have multiple concurrent bulk loads (**bcp** or bulk insert) that are each loading a separate data file. Unlike rowstore bulk loads into SQL Server, you don't need to specify `TABLOCK` because each bulk import thread loads data exclusively into separate rowgroups (compressed or delta rowgroups) with exclusive lock on it.

- **Reduced logging:** The data that is directly loaded into compressed row groups, leads to significant reduction in the size of the log. For example, if data was compressed 10x, the corresponding transaction log is roughly 10x smaller without requiring `TABLOCK` or Bulk-logged/Simple recovery model. Any data that goes to a delta rowgroup is fully logged. This includes any batch sizes that are less than 102,400 rows. Best practice is to use batchsize >= 102400. Since there's no `TABLOCK` required, you can load the data in parallel.

- **Minimal logging:** You can get further reduction in logging if you follow the prerequisites for [minimal logging](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/prerequisites-for-minimal-logging-in-bulk-import). However, unlike loading data into a rowstore, `TABLOCK` leads to an `X` (exclusive) lock on the table rather than a `BU` (bulk update) lock and therefore parallel data load can't be done. For more information on locking, see [Locking and row versioning](<../../../../05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>).

- **Locking optimization:** The `X` lock on a row group is automatically acquired when loading data into a compressed row group. However, when bulk loading into a delta rowgroup, an `X` lock is acquired for the rowgroup but Database Engine still acquires page and extent locks because the `X` rowgroup lock isn't a part of the lock hierarchy.

If you have a nonclustered B-tree index on a columnstore index, there's no locking or logging optimization for the index itself but the optimizations on clustered columnstore index as described previously are applicable.
