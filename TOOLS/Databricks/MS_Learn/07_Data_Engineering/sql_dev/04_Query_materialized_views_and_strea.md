---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sql_dev/04_Query_materialized_views_and_strea"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Lakeflow pipelines code with SQL - Query materialized views and streaming tables defined in your pipeline

[← Load data from object storage](<03_Load_data_from_object_storage.md>) · [overview ↑](<_index.md>) · section 4/4 of [Develop Lakeflow pipelines code with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Develop Lakeflow pipelines code in SQL: use `CREATE OR REFRESH` and the `STREAM` keyword to define materialized views and streaming tables from query results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example defines four datasets:

- A streaming table named `orders` that loads JSON data.
- A materialized view named `customers` that loads CSV data.
- A materialized view named `customer_orders` that joins records from the `orders` and `customers` datasets, casts the order timestamp to a date, and selects the `customer_id`, `order_number`, `state`, and `order_date` fields.
- A materialized view named `daily_orders_by_state` that aggregates the daily count of orders for each state.

Note

When querying views or tables in your pipeline, you can specify the catalog and schema directly, or you can use the defaults configured in your pipeline. In this example, the `orders`, `customers`, and `customer_orders` tables are written and read from the default catalog and schema configured for your pipeline.

Legacy publishing mode uses the `LIVE` schema to query other materialized views and streaming tables defined in your pipeline. In new pipelines, the `LIVE` schema syntax is silently ignored. See [LIVE schema (legacy)](<../live_schema.md>).

```sql
CREATE OR REFRESH STREAMING TABLE orders(
  CONSTRAINT valid_date
  EXPECT (order_datetime IS NOT NULL AND length(order_datetime) > 0)
  ON VIOLATION DROP ROW
)
AS SELECT * FROM STREAM read_files("/databricks-datasets/retail-org/sales_orders");

CREATE OR REFRESH MATERIALIZED VIEW customers
AS SELECT * FROM read_files("/databricks-datasets/retail-org/customers");

CREATE OR REFRESH MATERIALIZED VIEW customer_orders
AS SELECT
  c.customer_id,
  o.order_number,
  c.state,
  date(timestamp(int(o.order_datetime))) order_date
FROM orders o
INNER JOIN customers c
ON o.customer_id = c.customer_id;

CREATE OR REFRESH MATERIALIZED VIEW daily_orders_by_state
AS SELECT state, order_date, count(*) order_count
FROM customer_orders
GROUP BY state, order_date;
```

## Define a private table

You can use the `PRIVATE` clause when creating a materialized view or a streaming table. When you create a private table, you create the table, but do not create the metadata for the table. The `PRIVATE` clause instructs the pipeline to create a table that is available to the pipeline but should not be accessed outside the pipeline. To reduce processing time, a private table persists for the lifetime of the pipeline that creates it, and not just a single update.

Private tables can have the same name as tables in the catalog. If you specify an unqualified name for a table within a pipeline, if there is both a private table and a catalog table with that name, the private table is used.

Private tables were previously referred to as temporary tables.

## Permanently delete records from a materialized view or streaming table

To permanently delete records from a streaming table with deletion vectors enabled, such as for GDPR compliance, additional operations must be performed on the object's underlying Delta tables. To ensure the deletion of records from a streaming table, see [Permanently delete records from a streaming table](<../../09_Data_warehousing/streaming/_index.md>).

Materialized views always reflect the data in the underlying tables when they are refreshed. To delete data in a Materialized view, you must delete the data from the source and refresh the materialized view.

## Parameterize values used when declaring tables or views with SQL

Use `SET` to specify a configuration value in a query that declares a table or view, including Spark configurations. Any table or view you define in a source file after the `SET` statement has access to the defined value. Any Spark configurations specified using the `SET` statement are used when executing the Spark query for any table or view following the SET statement. To read a configuration value in a query, use the string interpolation syntax `${}`. The following example sets a Spark configuration value named `startDate` and uses that value in a query:

```
SET startDate='2025-01-01';

CREATE OR REFRESH MATERIALIZED VIEW filtered
AS SELECT * FROM src
WHERE date > ${startDate}
```

To specify multiple configuration values, use a separate `SET` statement for each value.

## Limitations

The `PIVOT` clause is not supported. The `pivot` operation in Spark requires the eager loading of input data to compute the output schema. This capability is not supported in pipelines.

Note

The `CREATE OR REFRESH LIVE TABLE` syntax to create a materialized view is deprecated. Instead, use `CREATE OR REFRESH MATERIALIZED VIEW`.
