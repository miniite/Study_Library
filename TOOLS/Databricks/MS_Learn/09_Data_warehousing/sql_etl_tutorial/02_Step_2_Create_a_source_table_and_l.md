---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/02_Step_2_Create_a_source_table_and_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Step 2: Create a source table and load data

[← Requirements](<01_Requirements.md>) · [Step 3: Query the change data feed →](<03_Step_3_Query_the_change_data_feed.md>) · section 2/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a `products` table with [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>) (CDF) enabled. CDF is a Delta Lake feature that records every insert, update, and delete as a queryable change log. This is similar to a CDC stream from a transactional source system, except the changes are captured directly within the Delta table rather than from an external log. You use CDF here to generate the change events that the downstream pipeline will consume.

1. Create the table and load initial records:

   ```sql
   CREATE OR REPLACE TABLE products (
     product_id INT,
     product_name STRING,
     category STRING,
     warehouse STRING
   )
   TBLPROPERTIES (delta.enableChangeDataFeed = true);

   INSERT INTO products VALUES
     (1, 'Spoon', 'Cutlery', 'Seattle'),
     (2, 'Fork', 'Cutlery', 'Portland'),
     (3, 'Knife', 'Cutlery', 'Denver'),
     (4, 'Chair', 'Furniture', 'Austin'),
     (5, 'Table', 'Furniture', 'Chicago'),
     (6, 'Lamp', 'Lighting', 'Boston'),
     (7, 'Mug', 'Kitchenware', 'Seattle'),
     (8, 'Plate', 'Kitchenware', 'Atlanta'),
     (9, 'Bowl', 'Kitchenware', 'Dallas'),
     (10, 'Glass', 'Kitchenware', 'Phoenix');
   ```
2. Simulate upstream changes, including new products, a warehouse move, and a category reassignment:

   ```sql
   INSERT INTO products VALUES
     (11, 'Napkin', 'Dining', 'San Francisco'),
     (12, 'Coaster', 'Dining', 'New York');

   UPDATE products SET warehouse = 'Los Angeles' WHERE product_id = 1;
   UPDATE products SET category = 'Dining' WHERE product_id = 2;
   ```
