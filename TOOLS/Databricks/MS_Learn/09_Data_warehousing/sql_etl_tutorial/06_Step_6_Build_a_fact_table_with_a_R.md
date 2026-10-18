---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/06_Step_6_Build_a_fact_table_with_a_R"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 6: Build a fact table with a REPLACE WHERE flow

[← Step 5: Process deletes through the pipeline](<05_Step_5_Process_deletes_through_the.md>) · [Step 7: Create an aggregate materialized view →](<07_Step_7_Create_an_aggregate_materia.md>) · section 6/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The dimension table in the previous steps uses `AUTO CDC` because it tracks the current and historical state of each product. Fact tables have different needs. A fact table records events, such as sales, and you typically reprocess only a recent window, for example, to correct late-arriving records. For this pattern, use an incremental [REPLACE WHERE flow](<../flows_replace_where/_index.md>), which overwrites only the rows that match a predicate and leaves all other rows untouched. For a full comparison of this construct with materialized views, see [When to use REPLACE WHERE vs. materialized views](<../replace_where_vs_materialized_views.md>).

1. Create a `product_sales` table and load a few sales events, some recent and some older:

   ```sql
   CREATE OR REPLACE TABLE product_sales (
     sale_id INT,
     product_id INT,
     quantity INT,
     sale_date DATE
   );

   INSERT INTO product_sales VALUES
     (101, 1, 3, current_date()),
     (102, 2, 1, current_date()),
     (103, 4, 5, date_add(current_date(), -2)),
     (104, 6, 2, date_add(current_date(), -10));
   ```
2. Create a fact table that recomputes only the last 7 days of sales on each refresh:

   ```sql
   CREATE OR REFRESH STREAMING TABLE product_sales_recent
   SCHEDULE REFRESH EVERY 1 DAY
   FLOW REPLACE WHERE sale_date >= date_add(current_date(), -7) BY NAME
   SELECT sale_id, product_id, quantity, sale_date
   FROM product_sales;
   ```

   - `FLOW REPLACE WHERE sale_date >= date_add(current_date(), -7)`: on each refresh, deletes the rows in the target that match the predicate, recomputes the source query for that same range, and inserts the results. Rows outside the 7-day window are left untouched.
   - `SCHEDULE REFRESH EVERY 1 DAY`: refreshes the table on the same daily schedule as the dimension table.
   - `BY NAME`: required. Matches columns by name instead of by position.

   The sale dated 10 days ago falls outside the predicate, so the flow doesn't load it. Only sales from the last 7 days are maintained.
3. Query the fact table:

   ```sql
   SELECT sale_id, product_id, quantity, sale_date
   FROM product_sales_recent
   ORDER BY sale_date DESC, sale_id;
   ```

   The result contains the three sales from the last 7 days. The `sale_date` values depend on the day you run the tutorial:

   | sale\_id | product\_id | quantity | sale\_date |
   | --- | --- | --- | --- |
   | 101 | 1 | 3 | Today |
   | 102 | 2 | 1 | Today |
   | 103 | 4 | 5 | 2 days ago |

   Sale 104 is not in the result because its date is outside the 7-day window.
