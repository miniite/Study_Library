---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/06_Measures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Measures

[← Fields](<05_Fields.md>) · [Derive column names from expressions →](<07_Derive_column_names_from_expressio.md>) · section 6/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Measures are expressions that produce results without a pre-determined level of aggregation. They must be expressed using aggregate functions. To reference a measure in a query, use the `MEASURE` function. Measures can reference base columns in the source data, earlier-defined fields, or earlier-defined measures.

Each measure definition includes the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Optional on Databricks Runtime 19 and above. The alias for the measure. If omitted, Azure Databricks derives the name from `expr`. See [Derive column names from expressions](#derived-column-names). For wildcard expressions, `name` isn't allowed. See [Bulk-import fields and measures with wildcards](#wildcard-expressions). |
| `expr` | String | Required. A SQL expression containing one or more aggregate functions. Can be a wildcard to import all measures from a metric view source. See [Bulk-import fields and measures with wildcards](#wildcard-expressions). |
| `comment` | String | Optional. Description of the measure. Appears in Unity Catalog and documentation tools. |
| `display_name` | String | Optional. Label that appears in visualization tools. Limited to 255 characters. Requires YAML specification 1.1. See [Metric view feature availability](<../feature_availability.md>). |
| `format` | Map | Optional. Format specification for how values are displayed. Requires YAML specification 1.1. See [Format specifications](<../agent_metadata/03_Format_specifications.md#format-specifications>). |
| `synonyms` | Array | Optional. Alternative names for AI and BI tools to discover the measure. Up to 10 synonyms, each limited to 255 characters. Requires YAML specification 1.1. See [Metric view feature availability](<../feature_availability.md>). |
| `window` | Array | Optional. Window specifications for windowed, cumulative, or semiadditive aggregations. When not specified, the measure behaves as a standard aggregate. See [Window measures](#window-measures). |

See [Aggregate functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#aggregate-functions) for a list of aggregate functions.

Example:

```yaml
measures:
  # Simple count measure
  - name: order_count
    expr: COUNT(1)
    display_name: 'Order Count'

  # Sum aggregation measure with synonyms
  - name: total_revenue
    expr: SUM(o_totalprice)
    comment: 'Gross revenue from all orders'
    display_name: 'Total Revenue'
    synonyms: ['revenue', 'total sales']

  # Distinct count measure
  - name: unique_customers
    expr: COUNT(DISTINCT o_custkey)
    display_name: 'Unique Customers'

  # Calculated measure combining multiple aggregations
  - name: avg_order_value
    expr: SUM(o_totalprice) / COUNT(DISTINCT o_orderkey)
    display_name: 'Avg Order Value'
    synonyms: ['AOV', 'average order']

  # Filtered measure with WHERE condition
  - name: open_order_revenue
    expr: SUM(o_totalprice) FILTER (WHERE o_orderstatus = 'O')
    display_name: 'Open Order Revenue'
    synonyms: ['backlog', 'outstanding revenue']
```
