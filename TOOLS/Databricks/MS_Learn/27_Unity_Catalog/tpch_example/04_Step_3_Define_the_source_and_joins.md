---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/04_Step_3_Define_the_source_and_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Step 3: Define the source and joins

[← Step 2: Set up the metric view](<03_Step_2_Set_up_the_metric_view.md>) · [Step 5: Define fields →](<05_Step_5_Define_fields.md>) · section 4/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Define the primary source table and join related tables:

- `source` sets the fact table (orders) as the grain.
- `joins` brings in customer data using a many-to-one relationship.
- The nested `nation` join demonstrates a snowflake schema pattern, joining through `customer` to reach geographic data, where nation is a subdimension of customer.

### Catalog Explorer UI

This example adds two joins, both **Many-to-one**, to model the snowflake schema.

To add the `customer` join:

1. In the editor, click **Join** in the upper-right corner to open the **Add join** dialog.
2. Search for `samples.tpch.customer`, click the table name, then click **Add**.
3. Set the join condition to `o_custkey = c_custkey`.
4. Under **Join Cardinality**, select **Many-to-one**. For guidance on choosing a cardinality, see [Join cardinality](<../joins/03_Join_cardinality.md#join-cardinality>).

Then add the nested `nation` join. Repeat the steps from the `customer` join, joining `samples.tpch.nation` on `c_nationkey = n_nationkey`. Nesting the join under `customer` models nation as a subdimension of customer.

For the full join dialog steps, see [Step 2: Add a join](<../create/_index.md>).

### YAML editor

```yaml
source: SELECT * FROM samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    'on': o_custkey = c_custkey
    joins:
      - name: nation
        source: samples.tpch.nation
        'on': c_nationkey = n_nationkey
```

## Step 4: Define a filter

A `filter` limits the source data, and it applies to all queries on the metric view. This tutorial limits the metric view to recent data.

### Catalog Explorer UI

To define the filter:

1. In the editor, click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Filter** in the upper-right corner.
2. Use the drop-down menus to set the **Column** to `o_orderdate`, the **Operator** to `>=`, and the **Value** to `1995-01-01`.

For more about filters, see [Step 3: Define a filter](<../create/_index.md>).

### YAML editor

```yaml
filter: o_orderdate >= '1995-01-01'
```
