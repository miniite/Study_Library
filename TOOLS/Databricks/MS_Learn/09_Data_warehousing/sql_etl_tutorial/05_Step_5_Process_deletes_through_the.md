---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/05_Step_5_Process_deletes_through_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 5: Process deletes through the pipeline

[← Step 4: Build an SCD Type 2 dimension with `AUTO CDC`](<04_Step_4_Build_an_SCD_Type_2_dimensi.md>) · [Step 6: Build a fact table with a REPLACE WHERE flow →](<06_Step_6_Build_a_fact_table_with_a_R.md>) · section 5/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now simulate two discontinued products by deleting them from the source table:

```sql
DELETE FROM products WHERE product_id = 9;
DELETE FROM products WHERE product_id = 10;
```

These delete events are recorded in the CDF log but the streaming table has not seen them yet. Refresh the streaming table to process the new events:

```sql
REFRESH STREAMING TABLE products_history;
```

Query the dimension table to verify the deletes were applied:

```sql
SELECT product_id, product_name, warehouse, __START_AT, __END_AT
FROM products_history
ORDER BY product_id, __START_AT;
```

Bowl and Glass are now closed out with `__END_AT` set, marking them as discontinued. All other current products remain unchanged. The streaming table only processed the new delete events without reprocessing the inserts and updates from the previous refresh.
