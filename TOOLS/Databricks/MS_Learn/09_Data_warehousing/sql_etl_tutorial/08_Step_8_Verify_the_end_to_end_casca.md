---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/08_Step_8_Verify_the_end_to_end_casca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 8: Verify the end-to-end cascade

[← Step 7: Create an aggregate materialized view](<07_Step_7_Create_an_aggregate_materia.md>) · [overview ↑](<_index.md>) · section 8/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To verify the full pipeline cascade, make a change to the source table and record a late-arriving sale for yesterday:

```sql
UPDATE products SET warehouse = 'Seattle' WHERE product_id = 3;

INSERT INTO product_sales VALUES (105, 3, 4, date_add(current_date(), -1));
```

The Knife moves from Denver to Seattle. The `UPDATE` triggers the full pipeline cascade, demonstrating how the three stages work together:

1. `products` records the change event in the change data feed.
2. `products_history` processes the event and adds a new version for the Knife.
3. `products_by_category` recomputes only the affected Cutlery row.

The fact table refreshes on its own schedule. To pick up the late-arriving sale now instead of waiting for the next scheduled refresh, refresh the fact table manually:

```sql
REFRESH STREAMING TABLE product_sales_recent;
```

The flow recomputes the last 7 days from `product_sales`, so sale 105 now appears in `product_sales_recent`.

Verify:

```sql
SELECT product_id, product_name, warehouse, __START_AT, __END_AT
FROM products_history
WHERE product_id = 3
ORDER BY __START_AT;

SELECT * FROM products_by_category ORDER BY active_products DESC;

SELECT sale_id, product_id, quantity, sale_date
FROM product_sales_recent
ORDER BY sale_date DESC, sale_id;
```

## Clean up

To clean up the resources created by this tutorial, use the following SQL:

```sql
DROP MATERIALIZED VIEW IF EXISTS products_by_category;
DROP TABLE IF EXISTS product_sales_recent;
DROP TABLE IF EXISTS product_sales;
DROP TABLE IF EXISTS products_history;
DROP TABLE IF EXISTS products;
```

## Additional resources

- [Streaming tables](<../../07_Data_Engineering/streaming_tables.md>)
- [Materialized views](<../../07_Data_Engineering/materialized_views.md>)
- [AUTO CDC FLOW Clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table-auto-cdc)
- [REPLACE WHERE flows for standalone streaming tables](<../flows_replace_where/_index.md>)
- [When to use REPLACE WHERE vs. materialized views](<../replace_where_vs_materialized_views.md>)
- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../../07_Data_Engineering/cdc/_index.md>)
- [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>)
