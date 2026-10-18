---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/04_Step_4_Build_an_SCD_Type_2_dimensi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 4: Build an SCD Type 2 dimension with `AUTO CDC`

[← Step 3: Query the change data feed](<03_Step_3_Query_the_change_data_feed.md>) · [Step 5: Process deletes through the pipeline →](<05_Step_5_Process_deletes_through_the.md>) · section 4/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A [streaming table](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table) processes data incrementally. On each refresh, it reads only the new rows since the last run, so it does not need to reprocess the full dataset. This makes it well-suited for high-volume or frequently changing sources.

[`AUTO CDC`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table-auto-cdc) adds change data capture processing on top of a streaming table. Instead of writing a `MERGE INTO` statement that manually handles inserts, updates, and deletes, you declare the business key and sequencing column and let Azure Databricks apply the correct logic. `AUTO CDC` also handles out-of-order events automatically, which is a common problem when using `MERGE INTO` to handle events arriving from distributed systems or batch loads with overlapping timestamps.

The following statement creates an SCD Type 2 table that preserves the full version history of each product. Each version gets `__START_AT` and `__END_AT` timestamps. A `NULL` in `__END_AT` marks the current version.

```sql
CREATE OR REFRESH STREAMING TABLE products_history
SCHEDULE REFRESH EVERY 1 DAY
FLOW AUTO CDC
FROM (
  SELECT * FROM STREAM products WITH (readChangeFeed = true)
  WHERE _change_type != 'update_preimage'
)
KEYS (product_id)
APPLY AS DELETE WHEN _change_type = 'delete'
SEQUENCE BY _commit_timestamp
COLUMNS * EXCEPT (_change_type, _commit_version, _commit_timestamp)
STORED AS SCD TYPE 2;
```

- `SCHEDULE REFRESH EVERY 1 DAY`: refreshes the table on a daily schedule.
- `FLOW AUTO CDC`: declares this as a CDC flow. Azure Databricks applies insert, update, and delete semantics automatically.
- `WHERE _change_type != 'update_preimage'`: skips preimages. The postimage already has the updated row.
- `KEYS (product_id)`: the business key. Events with the same key are merged into versioned rows.
- `APPLY AS DELETE WHEN _change_type = 'delete'`: closes out the current version when a delete event arrives. This lets you define the condition that identifies a delete event.
- `SEQUENCE BY _commit_timestamp`: establishes event ordering. Handles out-of-order arrivals correctly.
- `STORED AS SCD TYPE 2`: retains full history. `AUTO CDC` supports both SCD Type 1 and SCD Type 2.

Query the dimension table:

```sql
SELECT product_id, product_name, warehouse, __START_AT, __END_AT
FROM products_history
ORDER BY product_id, __START_AT;
```

- Spoon: two versions. Seattle (closed, `__END_AT` set) and Los Angeles (current, `__END_AT = NULL`).
- Fork: two versions. Cutlery category (closed) and Dining category (current).
- Napkin and Coaster: one version each (newly inserted, `__END_AT = NULL`).
- All other products: one version each (`__END_AT = NULL`).
