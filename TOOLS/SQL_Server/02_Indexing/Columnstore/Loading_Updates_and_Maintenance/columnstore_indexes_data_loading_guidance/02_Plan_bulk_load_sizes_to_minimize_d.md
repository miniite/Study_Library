---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance/columnstore_indexes_data_loading_guidance/02_Plan_bulk_load_sizes_to_minimize_d"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Loading_Updates_and_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - data loading guidance - Plan bulk load sizes to minimize delta rowgroups

[← What is bulk loading?](<01_What_is_bulk_loading.md>) · [Use a staging table to improve performance →](<03_Use_a_staging_table_to_improve_per.md>) · section 2/4 of [Columnstore indexes - data loading guidance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Data loading options and recommendations for loading data into a columnstore index by using the standard SQL bulk loading and trickle insert methods.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Columnstore indexes perform best when most of the rows are compressed into the columnstore and not sitting in delta rowgroups. It's best to size your loads so that rows go directly to the columnstore and bypass the deltastore as much as possible.

These scenarios describe when loaded rows go directly to the columnstore or when they go to the deltastore. In the example, each rowgroup can have 102,400-1,048,576 rows per rowgroup. In practice, the maximum size of a rowgroup can be smaller than 1,048,576 rows when there's memory pressure.

| Rows to bulk load | Rows added to the compressed rowgroup | Rows added to the delta rowgroup |
| --- | --- | --- |
| 102,000 | 0 | 102,000 |
| 145,000 | 145,000<br /><br />Rowgroup size: 145,000 | 0 |
| 1,048,577 | 1,048,576<br /><br />Rowgroup size: 1,048,576. | 1 |
| 2,252,152 | 2,252,152<br /><br />Rowgroup sizes: 1,048,576, 1,048,576, 155,000. | 0 |

The following example shows the results of loading 1,048,577 rows into a table. The results show that one COMPRESSED rowgroup in the columnstore (as compressed column segments), and 1 row in the deltastore.

```sql
SELECT object_id, index_id, partition_number, row_group_id, delta_store_hobt_id,
    state, state_desc, total_rows, deleted_rows, size_in_bytes
FROM sys.dm_db_column_store_row_group_physical_stats;
```

![Screenshot showing rowgroup and deltastore for a batch load.](<../../../../_media/sql_server_pdw_columnstore_batchload_49e312.png>)
