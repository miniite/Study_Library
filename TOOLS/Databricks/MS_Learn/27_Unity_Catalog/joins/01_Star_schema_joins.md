---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/joins/01_Star_schema_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Joins in metric views - Star schema joins

[← overview](<_index.md>) · [Snowflake schema joins →](<02_Snowflake_schema_joins.md>) · section 1/4 of [Joins in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Enrich metric view source data with joins to related tables: star schemas, snowflake schemas, one-to-many joins, and join cardinality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a star schema, the `source` is the fact table and joins with one or more dimension tables using a `LEFT OUTER JOIN`. Metric views join the fact and dimension tables needed for the specific query, based on the selected fields and measures.

Specify join columns using either an `on` clause (Boolean expression) or a `using` clause (shared column names). The join must follow a many-to-one relationship. In cases of many-to-many, the engine selects the first matching row from the joined dimension table.

The following example joins the `orders` fact table to the `customer` dimension table with an `on` clause, which takes a Boolean expression:

```yaml
version: 1.1
source: samples.tpch.orders

joins:
  # The on clause supports a Boolean expression
  - name: customer
    source: samples.tpch.customer
    on: source.o_custkey = customer.c_custkey

fields:
  # Field referencing a join column using dot notation
  - name: Customer name
    expr: customer.c_name
  - name: Customer market segment
    expr: customer.c_mktsegment

measures:
  # Measure referencing a join column
  - name: Total revenue
    expr: SUM(o_totalprice)
  - name: Order count
    expr: COUNT(1)
```

When the join columns have the same name in both tables, use a `using` clause instead of an `on` clause. The `using` clause takes an array of column names that exist in both the source and the joined table. No dataset in the `samples` catalog has tables that share a join column name, so the following example uses placeholder table and column names to illustrate the syntax:

```yaml
joins:
  - name: customer
    source: catalog.schema.customer
    using:
      - customer_id
```

Note

In an `on` clause, `source` refers to the metric view's source table and the join `name` refers to columns from the joined table. For example, `source.o_custkey = customer.c_custkey` joins the source table's `o_custkey` column to the `customer` table's `c_custkey` column. If no prefix is provided, the reference defaults to the joined table.
