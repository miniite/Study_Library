---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/joins/02_Snowflake_schema_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Joins in metric views - Snowflake schema joins

[← Star schema joins](<01_Star_schema_joins.md>) · [Join cardinality →](<03_Join_cardinality.md>) · section 2/4 of [Joins in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Enrich metric view source data with joins to related tables: star schemas, snowflake schemas, one-to-many joins, and join cardinality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A snowflake schema extends a star schema by normalizing dimension tables and connecting them to subdimensions. This creates a multi-level join structure.

To define a snowflake schema:

1. Create a metric view.
2. Add first-level (star schema) joins.
3. Join with other dimension tables.
4. Make nested attributes available by adding fields in your view.

The following example uses the TPC-H dataset to illustrate a snowflake schema showing the geographic hierarchy of orders. The example joins the orders table to customers, then to their nations (countries or regions), and finally to their regions (continents). The TPC-H dataset is available in the `samples` catalog in your Azure Databricks workspace.

```yaml
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    on: source.o_custkey = customer.c_custkey
    joins:
      - name: nation
        source: samples.tpch.nation
        on: customer.c_nationkey = nation.n_nationkey
        joins:
          - name: region
            source: samples.tpch.region
            on: nation.n_regionkey = region.r_regionkey

fields:
  - name: clerk
    expr: o_clerk
  - name: customer
    expr: customer
    comment: returns the full customer row as a struct
  - name: customer_name
    expr: customer.c_name
  - name: nation
    expr: customer.nation
  - name: nation_name
    expr: customer.nation.n_name
```
