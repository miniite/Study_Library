---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/basic_modeling/05_Work_with_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model metric views - Work with joins

[← Measures](<04_Measures.md>) · [Best practices →](<06_Best_practices.md>) · section 5/6 of [Model metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Define the core components of a Unity Catalog metric view: sources, fields, measures, filters, and joins, so every user reports the same value for each KPI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views support joins to enrich your source data with attributes from related tables. You can model star schemas (fact table joined to dimension tables), snowflake schemas (multi-level dimension joins), and one-to-many relationships (fact expansion from a dimensional source). For details on join types, cardinality, schema patterns, and restrictions, see [Joins in metric views](<../joins/_index.md>).

To define joins in the UI, see [Step 2: Add a join](<../create/_index.md>). To define joins in the YAML definition, use the patterns in the following sections.

Note

Joined tables can't include `ARRAY` or `MAP` type columns. To resolve arrays or maps to flat columns before joining, see [Resolve arrays and maps in the source](#arrays-and-maps).

### Model star schemas

In a star schema, the `source` is the fact table and joins with one or more dimension tables using a `LEFT OUTER JOIN`. Metric views join the fact and dimension tables needed for the specific query, based on the selected fields and measures.

Specify join columns using either an `on` clause (Boolean expression) or a `using` clause (shared column names). The join must follow a many-to-one relationship. In cases of many-to-many, the engine selects the first matching row from the joined dimension table.

The following example joins `orders` (fact table) to `customer` (dimension table) and exposes customer attributes as fields. Setting `rely.at_most_one_match: true` declares that the join is many-to-one (each order has exactly one customer), which allows the engine to optimize queries that filter on fields from the joined table.

Warning

Set `at_most_one_match: true` only when the relationship is many-to-one. This property is not validated at runtime. If the join produces a fan-out, measures return incorrect results.

See [Optimize joins with `rely`](<../yaml_reference/_index.md>).

```yaml
version: 1.1
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    on: source.o_custkey = customer.c_custkey

fields:
  - name: Customer name
    expr: customer.c_name

measures:
  - name: Total revenue
    expr: SUM(o_totalprice)
```

## YAML syntax and formatting

Metric view definitions follow standard YAML notation syntax. See [Metric view YAML syntax reference](<../yaml_reference/_index.md>) for the required syntax and formatting.
