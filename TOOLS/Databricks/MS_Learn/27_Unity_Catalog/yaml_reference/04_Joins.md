---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/04_Joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Joins

[← Parameters](<03_Parameters.md>) · [Fields →](<05_Fields.md>) · section 4/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Joins in metric views support both direct joins from a fact table to dimension tables ([star schema](https://www.databricks.com/glossary/star-schema)) and multi-hop joins across normalized dimension tables ([snowflake schemas](https://www.databricks.com/glossary/snowflake-schema)). You can also join to a SQL query using a `SELECT` statement. See [Use a SQL query as a source](<../basic_modeling/_index.md>).

Note

Joined tables can't include `MAP` type columns. To unpack values from `MAP` type columns, see [Explode nested elements from a map or array](<../../06_Data_guides/complex_types.md#map-array>).

Each join definition includes the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Required. Alias for the joined table or SQL query. Use this alias when referencing columns from the joined table in fields or measures. |
| `source` | String | Required. Three-part name of the table to join. Can also be a SQL query. |
| `on` | String | Conditional. Boolean expression defining the join condition. Required if `using` is not specified. |
| `using` | Array | Conditional. List of column names present in both the parent table and joined table. Required if `on` is not specified. |
| `cardinality` | String | Optional. Defaults to `many_to_one`. The relationship between the source and the joined table. Set to `one_to_many` to aggregate a table that has multiple matching rows per source row as a separate fact source. See [One-to-many joins](#one-to-many-joins). |
| `joins` | Array | Optional. A list of nested join definitions for snowflake schema modeling. See [Metric view feature availability](<../feature_availability.md>) for minimum runtime requirements. |
| `rely` | Map | Optional. Promises about the join that the analyzer can rely on to produce more efficient query plans. See [Optimize joins with `rely`](#join-rely). |

### Star schema joins

In a star schema, the `source` is the fact table and joins with one or more dimension tables using a `LEFT OUTER JOIN`. Metric views join the fact and dimension tables needed for the specific query, based on the selected columns.

Specify join columns using either an `ON` clause or a `USING` clause:

- `ON` clause: Uses a boolean expression to define the join condition.
- `USING` clause: Lists columns with the same name in both the parent table and the joined table.

The join must follow a many-to-one relationship. In cases of many-to-many, the first matching row from the joined dimension table is selected.

```yaml
version: 1.1
source: samples.tpch.lineitem

joins:
  - name: orders
    source: samples.tpch.orders
    on: source.l_orderkey = orders.o_orderkey

  - name: part
    source: samples.tpch.part
    on: source.l_partkey = part.p_partkey

fields:
  - name: Order Status
    expr: orders.o_orderstatus

  - name: Part Name
    expr: part.p_name

measures:
  - name: Total Revenue
    expr: SUM(l_extendedprice * (1 - l_discount))

  - name: Line Item Count
    expr: COUNT(1)
```

Note

The `source` namespace references columns from the metric view's source, while a join's `name` refers to columns from that joined table. For example, in `source.l_orderkey = orders.o_orderkey`, `source` refers to `lineitem` and `orders` refers to the joined table. If no prefix is provided in an `on` clause, the reference defaults to the joined table.

### Snowflake schema joins

A snowflake schema extends a star schema by normalizing dimension tables and connecting them to subdimensions. This creates a multi-level join structure. See [Metric view feature availability](<../feature_availability.md>) for minimum runtime requirements.

To define a snowflake schema, nest `joins` inside a parent join definition:

```yaml
version: 1.1
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    'on': o_custkey = c_custkey
    joins:
      - name: nation
        source: samples.tpch.nation
        'on': c_nationkey = n_nationkey

fields:
  - name: customer_nation
    expr: customer.nation.n_name
```

### One-to-many joins

The `cardinality` field sets the relationship between the source and a joined table. The default, `many_to_one`, treats the joined table as a dimension lookup. Set `cardinality: one_to_many` to treat the joined table as a fact source that the engine aggregates independently at the source grain, which lets a single source row match multiple rows in the joined table. One-to-many joins require Databricks Runtime 18.1 or above and YAML specification version 1.1. See [Metric view feature availability](<../feature_availability.md>).

The following rules apply to one-to-many joins:

- A one-to-many column can't be used in a `fields` definition, because a field must resolve to a single value per source row.
- A single aggregation function must reference columns from one source. You can apply arithmetic across the results of separate aggregations, such as `count(orders.order_id) / count(*)`.
- All descendants of a one-to-many join must also be `one_to_many`. Top-level sibling joins can mix cardinalities.
- Reference a column in a nested join with its full dot-path through the join names, such as `orders.order_items.item_id`.

Note

When a metric view uses a `one_to_many` join, its materializations qualify for exact match only. Rollup match is not available. See [Rollup match](<../materialization/06_Automatic_query_rewrite.md#rollup-match>).

The following example joins `orders` to a `customers` source with `cardinality: one_to_many` so that order measures aggregate without duplicating customer rows:

```yaml
version: 1.1
source: main.sales.customers

joins:
  - name: orders
    source: main.sales.orders
    on: orders.customer_id = source.customer_id
    cardinality: one_to_many

fields:
  - name: customer_name
    expr: customer_name

measures:
  - name: customer_count
    expr: count(*)
  - name: order_count
    expr: count(orders.order_id)
  - name: total_order_revenue
    expr: sum(orders.amount)
```

For conceptual details and nested and sibling join examples, see [Join cardinality](<../joins/03_Join_cardinality.md#join-cardinality>).

### Optimize joins with `rely`

Use the `rely` field on a join to declare guarantees about the relationship that the query analyzer uses when planning queries. These guarantees allow the engine to plan queries more efficiently and reduce data scanned, especially when fields from the joined table are referenced in filters.

The `rely` map supports the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `at_most_one_match` | Boolean | Optional. Defaults to `false`. When `true`, declares that at most one row in the joined table matches each row in the source (a many-to-one relationship that does not fan out). |

Warning

Set `at_most_one_match: true` only when the join is many-to-one. This relationship is not validated at runtime. If multiple rows in the joined table match a single source row, measures (such as `SUM` and `COUNT`) return incorrect results.

The following example enables `at_most_one_match` on a many-to-one join from `orders` to `customer`. Queries that filter or group by customer attributes benefit the most:

```yaml
version: 1.1
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    on: source.o_custkey = customer.c_custkey
    rely:
      at_most_one_match: true

fields:
  - name: Customer name
    expr: customer.c_name
  - name: Customer market segment
    expr: customer.c_mktsegment

measures:
  - name: Total revenue
    expr: SUM(o_totalprice)
```
