---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/03_Step_3_Query_the_change_data_feed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 3: Query the change data feed

[← Step 2: Create a source table and load data](<02_Step_2_Create_a_source_table_and_l.md>) · [Step 4: Build an SCD Type 2 dimension with `AUTO CDC` →](<04_Step_4_Build_an_SCD_Type_2_dimensi.md>) · section 3/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before building the downstream pipeline, it helps to look at the raw change events so you can understand what `AUTO CDC` will process. The `table_changes()` function reads the CDF log and returns every captured operation along with metadata columns:

```sql
SELECT
  product_id, product_name, warehouse,
  _change_type, _commit_version
FROM table_changes('products', 1)
ORDER BY _commit_version, product_id;
```

For example, the Spoon has three events: an `insert` (Seattle), an `update_preimage` (Seattle), and an `update_postimage` (Los Angeles).

Notice that a single logical change (for example, moving the Spoon to a different warehouse) produces multiple events: a preimage and a postimage. In a traditional warehouse, you would write a `MERGE` statement to reconcile all of these events into a target table, handling inserts, updates, and deletes with separate logic, and making sure events are applied in the correct order. This is exactly the complexity that `AUTO CDC` eliminates in the next step.
