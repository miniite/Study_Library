---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/06_Step_7_Define_measures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Step 7: Define measures

[← Step 5: Define fields](<05_Step_5_Define_fields.md>) · [Review the complete definition →](<07_Review_the_complete_definition.md>) · section 6/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Measures are the calculations users want to analyze. Define atomic measures first, then use composability to build complex metrics that reference earlier-defined measures with the `MEASURE()` function. Set the `display_name`, `format`, and `synonyms` for each measure as described in [Agent metadata](#agent-metadata). This tutorial adds:

- **Atomic measures:** `order_count`, `total_revenue`, and `unique_customers`, the simple aggregations that form the building blocks.
- **Composed measures:** `avg_order_value` and `revenue_per_customer`, which reference earlier-defined measures with `MEASURE()` instead of duplicating aggregation logic. If `total_revenue` changes, these measures automatically use the updated definition. See [Composability](<../advanced_techniques/14_Composability.md#composability>).
- **Filtered measures:** `open_order_revenue` and `fulfilled_order_revenue`, which use `FILTER (WHERE ...)` to create conditional metrics without separate fields.
- **Parameterized measure:** `discounted_revenue`, which references the `discount` parameter to apply a discount rate. See [Use parameters with metric views](<../use_parameters.md>).
- **Window measure:** `t7d_customers`, which calculates a rolling 7-day count of unique customers. See [Window measures](<../advanced_techniques/01_Window_measures.md#window-measures>) for more window measure patterns.

### Catalog Explorer UI

The editor adds a sample `COUNT(*)` measure automatically. Edit or remove it and add measures so that the metric view defines exactly the following. For each measure, click ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add**, then set the expression in **Builder** or **Custom** mode. Set the **Display name**, **Format**, and **Synonyms** as shown. Use 2 decimal places for currency formats and 0 decimal places for number formats.

1. **order\_count**: In **Builder** mode, select the **Count distinct** aggregation on `o_orderkey`. Set display name to `Order Count`, format to **Number**.
2. **total\_revenue**: In **Builder** mode, select the **Sum** aggregation on `o_totalprice`. Set display name to `Total Revenue`, format to **Currency (USD)**, synonyms to `revenue`, `sales`.
3. **discounted\_revenue**: In **Custom** mode, enter `SUM(o_totalprice * (1 - discount))`. Set display name to `Discounted Revenue`, format to **Currency (USD)**.
4. **unique\_customers**: In **Builder** mode, select the **Count distinct** aggregation on `o_custkey`. Set display name to `Unique Customers`, format to **Number**.
5. **avg\_order\_value**: In **Custom** mode, enter `MEASURE(total_revenue) / MEASURE(order_count)`. Set display name to `Avg Order Value`, format to **Currency (USD)**, synonyms to `AOV`.
6. **revenue\_per\_customer**: In **Custom** mode, enter `MEASURE(total_revenue) / MEASURE(unique_customers)`. Set display name to `Revenue per Customer`, format to **Currency (USD)**.
7. **open\_order\_revenue**: In **Custom** mode, enter `SUM(o_totalprice) FILTER (WHERE o_orderstatus = 'O')`. Set display name to `Open Order Revenue`, format to **Currency (USD)**, synonyms to `backlog`.
8. **fulfilled\_order\_revenue**: In **Custom** mode, enter `SUM(o_totalprice) FILTER (WHERE o_orderstatus = 'F')`. Set display name to `Fulfilled Revenue`, format to **Currency (USD)**.
9. **t7d\_customers**: In **Custom** mode, enter `COUNT(DISTINCT o_custkey)`. Then click **+ Window** and configure a window ordered by `order_date` with range `trailing 7 day` and `last` semiadditive aggregation. Set display name to `7-Day Rolling Customers`, format to **Number**.

For the full measure steps, see [Step 5: Add measures](<../create/_index.md>).

### YAML editor

```yaml
measures:
  - name: order_count
    expr: COUNT(DISTINCT o_orderkey)
    display_name: Order Count
    format:
      type: number
      decimal_places:
        type: exact
        places: 0
      abbreviation: compact

  - name: total_revenue
    expr: SUM(o_totalprice)
    display_name: Total Revenue
    format:
      type: currency
      currency_code: USD
      decimal_places:
        type: exact
        places: 2
      abbreviation: compact
    synonyms:
      - revenue
      - sales

  - name: discounted_revenue
    expr: SUM(o_totalprice * (1 - discount))
    display_name: Discounted Revenue
    format:
      type: currency
      currency_code: USD
      decimal_places:
        type: exact
        places: 2
      abbreviation: compact

  - name: unique_customers
    expr: COUNT(DISTINCT o_custkey)
    display_name: Unique Customers
    format:
      type: number
      decimal_places:
        type: exact
        places: 0
      abbreviation: compact

  - name: avg_order_value
    expr: MEASURE(total_revenue) / MEASURE(order_count)
    display_name: Avg Order Value
    format:
      type: currency
      currency_code: USD
      decimal_places:
        type: exact
        places: 2
      abbreviation: compact
    synonyms:
      - AOV

  - name: revenue_per_customer
    expr: MEASURE(total_revenue) / MEASURE(unique_customers)
    display_name: Revenue per Customer
    format:
      type: currency
      currency_code: USD
      decimal_places:
        type: exact
        places: 2
      abbreviation: compact

  - name: open_order_revenue
    expr: SUM(o_totalprice) FILTER (WHERE o_orderstatus = 'O')
    display_name: Open Order Revenue
    format:
      type: currency
      currency_code: USD
      decimal_places:
        type: exact
        places: 2
      abbreviation: compact
    synonyms:
      - backlog

  - name: fulfilled_order_revenue
    expr: SUM(o_totalprice) FILTER (WHERE o_orderstatus = 'F')
    display_name: Fulfilled Revenue
    format:
      type: currency
      currency_code: USD
      decimal_places:
        type: exact
        places: 2
      abbreviation: compact

  - name: t7d_customers
    expr: COUNT(DISTINCT o_custkey)
    window:
      - order: order_date
        semiadditive: last
        range: trailing 7 day
    display_name: 7-Day Rolling Customers
    format:
      type: number
      decimal_places:
        type: exact
        places: 0
```
