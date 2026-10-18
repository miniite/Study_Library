---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/05_Fields"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Fields

[← Joins](<04_Joins.md>) · [Measures →](<06_Measures.md>) · section 5/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

`fields` and `dimensions` are equivalent keywords in a metric view definition. `fields` is the preferred term and is used throughout this documentation. The Catalog Explorer low-code editor labels these columns **Fields**, but the YAML it generates uses the `dimensions` keyword. Existing metric views that use `dimensions` continue to work, and both keywords are accepted on new or updated definitions.

Fields are metric view columns used in `SELECT`, `WHERE`, and `GROUP BY` clauses at query time. Each expression must return a scalar value. Fields can reference columns from the source data or earlier-defined fields in the metric view.

A field can be either:

- A categorical or grouping column, such as a region, status, or department.
- An unaggregated numeric column, such as an age, price, or quantity. Numeric fields can be aggregated at query time using SQL functions such as `SUM` or `AVG`.

Each field definition includes the following properties:

| Property | Type | Description |
| --- | --- | --- |
| `name` | String | Optional on Databricks Runtime 19 and above. The column alias for the field. If omitted, Azure Databricks derives the name from `expr`. See [Derive column names from expressions](#derived-column-names). For wildcard expressions, `name` isn't allowed. See [Bulk-import fields and measures with wildcards](#wildcard-expressions). |
| `expr` | String | Required. A SQL expression that can reference columns from the source data or a previously defined field. Can be a wildcard to import all columns from the source or a joined table. See [Bulk-import fields and measures with wildcards](#wildcard-expressions). |
| `comment` | String | Optional. Description of the field. Appears in Unity Catalog and documentation tools. |
| `display_name` | String | Optional. Label that appears in visualization tools. Limited to 255 characters. Requires YAML specification 1.1. See [Metric view feature availability](<../feature_availability.md>). |
| `format` | Map | Optional. Format specification for how values are displayed. Requires YAML specification 1.1. See [Format specifications](<../agent_metadata/03_Format_specifications.md#format-specifications>). |
| `synonyms` | Array | Optional. Alternative names for AI and BI tools to discover the field. Up to 10 synonyms, each limited to 255 characters. Requires YAML specification 1.1. See [Synonyms](<../agent_metadata/02_Synonyms.md#synonyms>). |

Warning

String-like metric view fields are always `STRING`, even when the source column is `CHAR` or `VARCHAR`. Because `CHAR(n)` space-padding is lost, comparisons can return different results. For example, `column = 'COLLEGE'` matches a `CHAR(10)` value in the source table (which is space-padded) but not in the metric view field.

Example:

```yaml
fields:
  # Basic field
  - name: order_date
    expr: o_orderdate
    comment: 'Date the order was placed'
    display_name: 'Order Date'

  # Field with SQL expression
  - name: order_month
    expr: DATE_TRUNC('MONTH', o_orderdate)
    display_name: 'Order Month'

  # Field with synonyms
  - name: order_status
    expr: CASE
      WHEN o_orderstatus = 'O' THEN 'Open'
      WHEN o_orderstatus = 'P' THEN 'Processing'
      WHEN o_orderstatus = 'F' THEN 'Fulfilled'
      END
    display_name: 'Order Status'
    synonyms: ['status', 'fulfillment status']
```
