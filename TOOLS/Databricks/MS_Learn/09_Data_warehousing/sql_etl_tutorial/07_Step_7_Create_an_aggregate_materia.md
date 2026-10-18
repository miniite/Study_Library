---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/07_Step_7_Create_an_aggregate_materia"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 7: Create an aggregate materialized view

[← Step 6: Build a fact table with a REPLACE WHERE flow](<06_Step_6_Build_a_fact_table_with_a_R.md>) · [Step 8: Verify the end-to-end cascade →](<08_Step_8_Verify_the_end_to_end_casca.md>) · section 7/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that you have a dimension table that stays current with source changes, you can add a reporting layer on top.

A [materialized view](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view) stores pre-computed query results as a physical table. Unlike a regular view, which re-executes the query each time you read from it, a materialized view persists the results and only recomputes the rows affected by upstream changes on each refresh. This makes it well-suited for dashboards and reports where query performance matters.

```sql
CREATE OR REPLACE MATERIALIZED VIEW products_by_category
SCHEDULE REFRESH EVERY 1 DAY
AS
SELECT
  category,
  COUNT(*) AS active_products
FROM products_history
WHERE __END_AT IS NULL
GROUP BY category;
```

`SCHEDULE REFRESH EVERY 1 DAY` means this view refreshes on a daily schedule. Combined with the same schedule on the streaming table, you now have a three-stage pipeline where changes to the source table cascade through the dimension and into the aggregate on each refresh cycle. You don't need to refresh the dimension or the aggregate manually.

```sql
SELECT * FROM products_by_category ORDER BY active_products DESC;
```
