---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/05_Step_5_Define_fields"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Step 5: Define fields

[← Step 3: Define the source and joins](<04_Step_3_Define_the_source_and_joins.md>) · [Step 7: Define measures →](<06_Step_7_Define_measures.md>) · section 5/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fields are the attributes users group and filter by. A field can be a categorical column (such as region or status) or an unaggregated numeric column (such as age or quantity) that users aggregate at query time.

### Agent metadata

Each field and measure in this tutorial includes [agent metadata](<../agent_metadata/_index.md>) properties that improve how your metric view works with dashboards and AI tools:

- **`display_name`:** A readable label that appears in visualizations instead of the technical column name.
- **`synonyms`:** Alternate names that help AI tools like Genie discover fields and measures through natural language queries.
- **`format`:** How values display in downstream surfaces such as dashboards, notebooks, and SQL query results, for example as currency, number, or percentage.

These properties are optional but recommended. The field and measure definitions in the following steps include them inline.

### Field definitions

This tutorial adds:

- **Time fields:** `order_date`, `order_month`, and `order_year` at multiple granularities to support different analysis needs.
- **Transformed fields:** `order_status` and `order_priority`, which use `CASE` and `SPLIT` to convert source codes into readable labels.
- **Joined fields:** `customer_name`, `market_segment`, and `customer_nation`, which reference joined tables using the join name. Nested join columns use chained dot notation, such as `customer.nation.n_name`, to traverse the snowflake schema.

#### Catalog Explorer UI

The editor adds all source columns to the **Fields** tab automatically. Edit, rename, remove, and add fields so that the metric view defines exactly the following. For each field, click its name to edit it or click ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** to create it, then set the expression in **Builder** or **Custom** mode. Set the **Display name** and **Synonyms** for each field as shown.

1. **order\_date**: In **Builder** mode, select the `o_orderdate` column. Set display name to `Order Date`.
2. **order\_month**: In **Custom** mode, enter `DATE_TRUNC('MONTH', order_date)`. Set display name to `Order Month`.
3. **order\_year**: In **Custom** mode, enter `YEAR(order_date)`. Set display name to `Order Year`.
4. **order\_status**: In **Custom** mode, enter the following expression. Set display name to `Order Status` and synonyms to `status`, `fulfillment status`.

   ```sql
   CASE o_orderstatus
     WHEN 'O' THEN 'Open'
     WHEN 'P' THEN 'Processing'
     WHEN 'F' THEN 'Fulfilled'
   END
   ```
5. **order\_priority**: In **Custom** mode, enter `SPLIT(o_orderpriority, '-')[0]`. Set display name to `Priority`.
6. **customer\_name**: In **Builder** mode, select the `c_name` column from the joined `customer` table. Set display name to `Customer Name`.
7. **market\_segment**: In **Builder** mode, select the `c_mktsegment` column from the joined `customer` table. Set display name to `Market Segment` and synonyms to `segment`, `industry`.
8. **customer\_nation**: In **Custom** mode, enter `customer.nation.n_name` to reference the nested `nation` join. Set display name to `Country` and synonyms to `nation`, `country`.

For the full field steps, see [Step 4: Add fields](<../create/_index.md>).

#### YAML editor

```yaml
fields:
  - name: order_date
    expr: o_orderdate
    display_name: Order Date

  - name: order_month
    expr: "DATE_TRUNC('MONTH', order_date)"
    display_name: Order Month

  - name: order_year
    expr: YEAR(order_date)
    display_name: Order Year

  - name: order_status
    expr: |-
      CASE o_orderstatus
        WHEN 'O' THEN 'Open'
        WHEN 'P' THEN 'Processing'
        WHEN 'F' THEN 'Fulfilled'
      END
    display_name: Order Status
    synonyms:
      - status
      - fulfillment status

  - name: order_priority
    expr: "SPLIT(o_orderpriority, '-')[0]"
    display_name: Priority

  - name: customer_name
    expr: customer.c_name
    display_name: Customer Name

  - name: market_segment
    expr: customer.c_mktsegment
    display_name: Market Segment
    synonyms:
      - segment
      - industry

  - name: customer_nation
    expr: customer.nation.n_name
    display_name: Country
    synonyms:
      - nation
      - country
```

## Step 6: Define parameters

Parameters let you pass values into the metric view when you query it, so a single definition can serve many query variants. This tutorial adds a `discount` parameter that a later measure uses to calculate discounted revenue. The parameter has a default of `0`, so queries that don't pass a value return undiscounted revenue. For more about parameters, see [Use parameters with metric views](<../use_parameters.md>).

### Catalog Explorer UI

In the editor heading, click **Add parameter**. Enter `discount` as the name, then enter a default value of `0` and select the `double` data type.

### YAML editor

```yaml
parameters:
  - name: discount
    data_type: double
    default: 0
```
