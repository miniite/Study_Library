---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Requirements

[← overview](<_index.md>) · [Step 1: Create the metric view and open the editor →](<02_Step_1_Create_the_metric_view_and.md>) · section 1/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must have:

- A workspace enabled for Unity Catalog.
- A SQL warehouse or compute resource running Databricks Runtime 17.3 or above.

For the full list of privileges required to create a metric view, see [Prerequisites](<../create/01_Prerequisites.md#prerequisites>).

Note

Creating a metric view is supported on Databricks Runtime 16.4 and above. This tutorial uses features that require Databricks Runtime 17.3 or above, and some steps require a later runtime. For the minimum runtime for each feature, see [Metric view feature availability](<../feature_availability.md>).

## The data model

The TPC-H dataset models a wholesale supply chain. This tutorial uses three tables joined in a snowflake schema:

- `orders` joins to `customer` on `o_custkey = c_custkey`
- `customer` joins to `nation` on `c_nationkey = n_nationkey`

| Table | Role | Key columns |
| --- | --- | --- |
| `orders` | Fact table (order transactions) | `o_orderkey`, `o_custkey`, `o_totalprice`, `o_orderdate`, `o_orderstatus` |
| `customer` | Dimension table (customer details) | `c_custkey`, `c_name`, `c_mktsegment`, `c_nationkey` |
| `nation` | Dimension table (country or region reference) | `n_nationkey`, `n_name`, `n_regionkey` |
