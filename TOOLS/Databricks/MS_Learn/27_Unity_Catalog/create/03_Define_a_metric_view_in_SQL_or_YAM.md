---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create/03_Define_a_metric_view_in_SQL_or_YAM"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a metric view - Define a metric view in SQL or YAML

[← Create a metric view](<02_Create_a_metric_view.md>) · [Use Genie Code →](<04_Use_Genie_Code.md>) · section 3/4 of [Create a metric view](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create metric views in Catalog Explorer using a visual editor for fields and measures, with no SQL or YAML required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instead of building a metric view in the UI, you can define it directly in YAML, or in SQL using the `CREATE VIEW` statement with the `WITH METRICS` clause. The following is the complete definition of the example metric view. It is a filtered view of `samples.tpch.orders` joined to `samples.tpch.customer`, with fields for order month, order status, and customer market segment, and measures for order count, total revenue, and revenue per customer.

Note

These examples use the `fields` keyword. When you build a metric view in the low-code editor, the YAML it generates uses the equivalent `dimensions` keyword instead. See [Fields](<../yaml_reference/05_Fields.md#fields>).

### YAML definition

To define the metric view directly in YAML, use the following definition:

View the YAML definition

```yaml
version: 1.1
comment: 'Orders KPIs for sales analysis'
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    'on': source.o_custkey = customer.c_custkey
    rely:
      at_most_one_match: true

filter: source.o_orderdate > '1990-01-01'

fields:
  - name: Order Month
    expr: DATE_TRUNC('MONTH', source.o_orderdate)
    comment: 'Month of order'

  - name: Order Status
    expr: |-
      CASE
        WHEN source.o_orderstatus = 'O' THEN 'Open'
        WHEN source.o_orderstatus = 'P' THEN 'Processing'
        WHEN source.o_orderstatus = 'F' THEN 'Fulfilled'
      END
    comment: 'Status of order'

  - name: Market Segment
    expr: customer.c_mktsegment
    comment: 'Customer market segment'

measures:
  - name: Order Count
    expr: COUNT(1)
    comment: 'Total number of orders'

  - name: Total Revenue
    expr: SUM(source.o_totalprice)
    comment: 'Sum of all order prices'

  - name: Total Revenue per Customer
    expr: SUM(source.o_totalprice) / COUNT(DISTINCT source.o_custkey)
    comment: 'Average revenue per unique customer'
```

For complete YAML syntax details, see [Metric view YAML syntax reference](<../yaml_reference/_index.md>).

### SQL statement

To create the metric view in SQL, wrap the YAML definition in a `CREATE VIEW` statement with the `WITH METRICS` clause, and place the YAML between `$$` delimiters:

View the SQL statement

```sql
CREATE OR REPLACE VIEW orders_metric_view WITH METRICS LANGUAGE YAML AS
$$
  version: 1.1
  comment: "Orders KPIs for sales analysis"
  source: samples.tpch.orders

  joins:
    - name: customer
      source: samples.tpch.customer
      'on': source.o_custkey = customer.c_custkey
      rely:
        at_most_one_match: true

  filter: source.o_orderdate > '1990-01-01'

  fields:
    - name: Order Month
      expr: DATE_TRUNC('MONTH', source.o_orderdate)
      comment: "Month of order"

    - name: Order Status
      expr: |-
        CASE
          WHEN source.o_orderstatus = 'O' THEN 'Open'
          WHEN source.o_orderstatus = 'P' THEN 'Processing'
          WHEN source.o_orderstatus = 'F' THEN 'Fulfilled'
        END
      comment: "Status of order"

    - name: Market Segment
      expr: customer.c_mktsegment
      comment: "Customer market segment"

  measures:
    - name: Order Count
      expr: COUNT(1)
      comment: "Total number of orders"

    - name: Total Revenue
      expr: SUM(source.o_totalprice)
      comment: "Sum of all order prices"

    - name: Total Revenue per Customer
      expr: SUM(source.o_totalprice) / COUNT(DISTINCT source.o_custkey)
      comment: "Average revenue per unique customer"
$$
```

### Bulk-import fields and measures with wildcards

**Applies to:** Databricks Runtime 18.2 and above with YAML specification 1.1

Instead of listing every field, you can use a wildcard in an `expr` to import all columns from the source or a joined table. This is useful when you want the metric view to expose every column from an upstream asset. Omit `name` on a wildcard, because Azure Databricks derives each column name from the source. You can mix wildcards with explicitly defined fields and measures.

The following definition imports all fields from the source except one, adds a field from the joined `customer` table, and defines an explicit measure:

```yaml
version: 1.1
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    'on': source.o_custkey = customer.c_custkey

fields:
  - expr: source.* EXCEPT (o_comment)
  - name: Market Segment
    expr: customer.c_mktsegment

measures:
  - name: Order Count
    expr: COUNT(1)
```

For the full wildcard syntax, including importing all columns from a joined table (`customer.*`), struct expansion, and resolving name collisions, see [Bulk-import fields and measures with wildcards](<../yaml_reference/_index.md>).
