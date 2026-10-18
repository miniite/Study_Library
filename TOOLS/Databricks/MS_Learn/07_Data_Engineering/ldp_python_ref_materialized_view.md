---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_materialized_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-materialized-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# materialized_view

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-materialized-view)

<!-- explainer:start -->
> **From Microsoft Learn** - Define a materialized view in Lakeflow pipelines with the `@materialized_view` Python decorator applied to a batch query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-materialized-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-materialized-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `@materialized_view` decorator can be used to define materialized views in a Lakeflow pipeline or standalone pipeline.

To define a materialized view, apply `@materialized_view` to a query that performs a batch read against a data source.

You can also apply `@materialized_view` outside a pipeline, in a notebook on serverless general compute, to define a standalone materialized view. In that case, you can't pass `private`, use a `REFRESH` statement, or set a refresh schedule. Re-run the decorator to refresh the table, adding `full_refresh=True` for a full refresh. See [Define tables with the pipelines decorators](<../09_Data_warehousing/using_python/_index.md>).

## Syntax

```python
from pyspark import pipelines as dp

@dp.materialized_view(
  name="<name>",
  comment="<comment>",
  spark_conf = {"<key>" : "<value>", "<key>" : "<value>"},
  table_properties = {"<key>" : "<value>", "<key>" : "<value>"},
  path = "<storage-location-path>",
  partition_cols = ["<partition-column>", "<partition-column>"],
  cluster_by_auto = False,
  cluster_by = ["<clustering-column>", "<clustering-column>"],
  schema = "schema-definition",
  refresh_policy = None,
  row_filter = "row-filter-clause",
  private = False)
@dp.expect(...)
def <function-name>():
    return (<query>)
```

## Parameters

**`@dp.expect()`** is an optional expectation clause. You can include multiple expectations. See [Expectations](<ldp_python_ref_expectations.md>).

| Parameter | Type | Description |
| --- | --- | --- |
| **function** | `function` | Required. A function that returns an Apache Spark batch DataFrame from a user-defined query. |
| `name` | `str` | The table name. If not provided, defaults to the function name. |
| `comment` | `str` | A description for the table. |
| `spark_conf` | `dict` | A list of Spark configurations for the execution of this query |
| `table_properties` | `dict` | A `dict` of [table properties](<properties/_index.md>) for the table. |
| `path` | `str` | A storage location for table data. If not set, use the managed storage location for the schema containing the table. |
| `partition_cols` | `list` | A list of one or more columns to use for partitioning the table. |
| `cluster_by_auto` | `bool` | Enable automatic liquid clustering on the table. This can be combined with `cluster_by` and define the columns to be used as initial clustering keys, followed by monitoring and automatic key selection updates based on the workload. See [Automatic liquid clustering](<../21_Tables/clustering/_index.md>). |
| `cluster_by` | `list` | Enable liquid clustering on the table and define the columns to use as clustering keys. See [Use liquid clustering for tables](<../21_Tables/clustering/_index.md>). |
| `schema` | `str` or `StructType` | A schema definition for the table. Schemas can be defined as a SQL DDL string or with a Python `StructType`. |
| `private` | `bool` | Create a table, but do not publish the table to the metastore. That table is available to the pipeline but is not accessible outside the pipeline. Private tables persist for the lifetime of the pipeline. The default is `False`. |
| `refresh_policy` | `str` | A string that defines the refresh policy for the materialized view. One of: `auto`, `incremental`, `incremental_strict`, or `full`. See [Refresh policy](<incremental_refresh/08_Refresh_policy.md#refresh-policy>), and [REFRESH POLICY clause (pipelines)](<ldp_sql_ref_create_materialized_view_refresh.md>). The default is `auto`. |
| `row_filter` | `str` | (Public Preview) A row filter clause for the table. See [Publish tables with row filters and column masks](<unity_catalog/_index.md>). |

Specifying a schema is optional and can be done with PySpark `StructType` or SQL DDL. When you specify a schema, you can optionally include generated columns, column masks, and primary and foreign keys. See:

- [Delta Lake generated columns](<../21_Tables/generated_columns/_index.md>)
- [Constraints on Azure Databricks](<../21_Tables/constraints.md>)
- [Publish tables with row filters and column masks](<unity_catalog/_index.md>).

## Examples

```python
from pyspark import pipelines as dp

# Specify a schema
sales_schema = StructType([
  StructField("customer_id", StringType(), True),
  StructField("customer_name", StringType(), True),
  StructField("number_of_line_items", StringType(), True),
  StructField("order_datetime", StringType(), True),
  StructField("order_number", LongType(), True)]
)
@dp.materialized_view(
  comment="Raw data on sales",
  schema=sales_schema)
def sales():
  return ("...")

# Specify a schema with SQL DDL, use a generated column, and set clustering columns
@dp.materialized_view(
  comment="Raw data on sales",
  schema="""
    customer_id STRING,
    customer_name STRING,
    number_of_line_items STRING,
    order_datetime STRING,
    order_number LONG,
    order_day_of_week STRING GENERATED ALWAYS AS (dayofweek(order_datetime))
    """,
  cluster_by = ["order_day_of_week", "customer_id"])
def sales():
  return ("...")

# Use automatic liquid clustering to let Databricks choose the clustering columns
@dp.materialized_view(
  comment="Raw data on sales",
  cluster_by_auto=True)
def sales():
  return ("...")

# Specify partition columns
@dp.materialized_view(
  comment="Raw data on sales",
  schema="""
    customer_id STRING,
    customer_name STRING,
    number_of_line_items STRING,
    order_datetime STRING,
    order_number LONG,
    order_day_of_week STRING GENERATED ALWAYS AS (dayofweek(order_datetime))
    """,
  partition_cols = ["order_day_of_week"])
def sales():
  return ("...")

# Specify table constraints
@dp.materialized_view(
   schema="""
    customer_id STRING NOT NULL PRIMARY KEY,
    customer_name STRING,
    number_of_line_items STRING,
    order_datetime STRING,
    order_number LONG,
    order_day_of_week STRING GENERATED ALWAYS AS (dayofweek(order_datetime)),
    CONSTRAINT fk_customer_id FOREIGN KEY (customer_id) REFERENCES main.default.customers(customer_id)
    """)
def sales():
   return ("...")

# Specify a row filter and column mask
@dp.materialized_view(
   schema="""
    id int COMMENT 'This is the customer ID',
    name string COMMENT 'This is the customer full name',
    region string,
    ssn string MASK catalog.schema.ssn_mask_fn USING COLUMNS (region)
    """,
  row_filter = "ROW FILTER catalog.schema.us_filter_fn ON (region, name)")
def sales():
   return ("...")

# Specify a refresh policy
@dp.materialized_view(
  refresh_policy = 'incremental_strict'
)
def sales():
  return ("...")
```
