---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/basic_modeling/02_Define_a_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model metric views - Define a source

[← Core components](<01_Core_components.md>) · [Fields →](<03_Fields.md>) · section 2/6 of [Model metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Define the core components of a Unity Catalog metric view: sources, fields, measures, filters, and joins, so every user reports the same value for each KPI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use a table-like asset or a SQL query as the source for your metric view. You must have at least `SELECT` privileges on any referenced asset.

A *table-like asset* is any Unity Catalog object that exposes a tabular schema and supports `SELECT` queries, including tables, views, materialized views, streaming tables, foreign tables, system tables, and metric views.

### Use a table-like asset as a source

To use a table-like asset as a source, specify the fully qualified name. For example: `samples.tpch.orders`.

### Use a metric view as a source

You can use an existing metric view as the source for a new metric view:

```yaml
version: 1.1

source: views.examples.source_metric_view

fields:
  - name: Order month
    expr: '`Order Month`'

measures:
  - name: Latest order month
    expr: MAX(`Order month`)
  - name: Latest order year
    expr: "DATE_TRUNC('year', MEASURE(`Latest order month`))"
```

When using a metric view as a source, the same composability rules apply for referencing fields and measures. See [Composability](<../advanced_techniques/14_Composability.md#composability>).

### Use a SQL query as a source

To use a SQL query, write the query text directly in the YAML:

```yaml
version: 1.1

source: SELECT * FROM samples.tpch.orders o LEFT JOIN samples.tpch.customer c ON o.o_custkey
  = c.c_custkey

fields:
  - name: Order key
    expr: o_orderkey

measures:
  - name: Order Count
    expr: COUNT(o_orderkey)
```

Note

When using a SQL query as a source with a `JOIN` clause, set primary and foreign key constraints on underlying tables and use the `RELY` option for optimal query performance. See [Declare primary key, foreign key, and unique constraints](<../../21_Tables/constraints.md#pk-fk>) and [Query optimization using primary key and unique constraints](<../../09_Data_warehousing/query_optimization_constraints.md>).

### Resolve arrays and maps in the source

Fields, measures, and joins all operate on flat, scalar columns. If your source data has `ARRAY` or `MAP` type columns, resolve them to flat columns in the `source` query before referencing them elsewhere in the metric view. There are two transformation strategies, depending on whether you want one row per array element or a single value per source row. Both apply whether the array is in the top-level source or in a table you join to. See [Transform complex data types](<../../06_Data_guides/complex_types.md>) for the full set of transformation functions.

No dataset in the `samples` catalog has an array column, so the examples in this section use an `orders` view that has a `line_items` array of structs. Use the following example to create a view with a field that is an array. Replace `catalog.schema` with the catalog and schema you want to write to. You must have permissions to create objects in that schema.

```sql
CREATE OR REPLACE VIEW catalog.schema.orders AS
SELECT
  o.o_orderkey,
  o.o_custkey,
  o.o_orderdate,
  o.o_orderstatus,
  collect_list(named_struct(
    'product_id', l.l_partkey,
    'quantity', cast(l.l_quantity as int)
  )) AS line_items
FROM samples.tpch.orders o
JOIN samples.tpch.lineitem l ON o.o_orderkey = l.l_orderkey
GROUP BY o.o_orderkey, o.o_custkey, o.o_orderdate, o.o_orderstatus;
```

#### Flatten an array into rows

To analyze each array element as its own row, use `explode()` in the `source` query to unpack the array. Each element becomes a separate row, and the source row's other columns repeat for each element. See [Explode nested elements from a map or array](<../../06_Data_guides/complex_types.md#map-array>).

The following example unpacks the `line_items` array so each item becomes a row:

```yaml
version: 1.1
source: |
  SELECT o_orderkey, o_custkey, item.product_id, item.quantity
  FROM catalog.schema.orders
  LATERAL VIEW explode(line_items) AS item

fields:
  - name: Product
    expr: product_id

measures:
  - name: Total quantity
    expr: SUM(quantity)
  - name: Line item count
    expr: COUNT(1)
```

Exploding the array in the `source` multiplies the source rows, so an aggregation such as `COUNT(1)` counts array elements, not the original rows. To also measure the original rows without fan-out, model the exploded table as a `one_to_many` join instead. See [One-to-many joins](<../joins/_index.md>).

#### Aggregate an array into a single value

To reduce an array to one value per source row without changing the row count, apply a scalar array function in the `source` query, such as `aggregate()`, `array_size()`, or `reduce()`. Each source row keeps its grain, and the computed column is available to fields and measures.

The following example computes the item count and total quantity of the `line_items` array per order:

```yaml
version: 1.1
source: |
  SELECT o_orderkey, o_custkey,
    array_size(line_items) AS item_count,
    aggregate(line_items, 0, (acc, x) -> acc + x.quantity) AS total_quantity
  FROM catalog.schema.orders

measures:
  - name: Total quantity
    expr: SUM(total_quantity)
  - name: Average items per order
    expr: AVG(item_count)
```

Because the source query reduces the array before the metric view processes it, the source keeps one row per order and measures aggregate across orders as usual.

#### Resolve an array in a joined table

The same rule applies when the array lives in a table you want to join, not in the top-level source. A join operates on flat columns, so resolve the array in the joined table's own `source` subquery before the join. Write the join `source` as a SQL query that flattens or aggregates the array, then join on the resulting columns. See [Joins in metric views](<../joins/_index.md>).

The following example uses `customer` as the source and joins the `orders` view with `cardinality: one_to_many`. The join `source` aggregates each order's `line_items` array to a scalar `total_quantity` before the join, so the metric view can sum it per customer without duplicating customer rows:

```yaml
version: 1.1
source: samples.tpch.customer

joins:
  - name: orders
    source: |
      SELECT o_orderkey, o_custkey,
        aggregate(line_items, 0, (acc, x) -> acc + x.quantity) AS total_quantity
      FROM catalog.schema.orders
    on: orders.o_custkey = source.c_custkey
    cardinality: one_to_many

fields:
  - name: Customer name
    expr: c_name

measures:
  - name: Total quantity
    expr: SUM(orders.total_quantity)
  - name: Order count
    expr: COUNT(orders.o_orderkey)
```

To instead treat each array element as its own row in the joined table, flatten the array with `explode()` in the join `source` in the same way. See [Flatten an array into rows](#flatten-array).
