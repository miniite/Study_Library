---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/03_Parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Parameters

[← Source](<02_Source.md>) · [Joins →](<04_Joins.md>) · section 3/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `parameters` block defines named values that callers pass when they query the metric view as a table-valued function. For when and how to use parameters, including querying a parameterized metric view, see [Use parameters with metric views](<../use_parameters.md>).

Each parameter definition includes the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Required. The parameter name. Reference the parameter by this name in field and measure expressions, and pass it as a named argument when you query the metric view. |
| `data_type` | String | Required. The SQL data type of the parameter, such as `double`, `int`, `string`, or `date`. |
| `default` | Varies | Optional. The value used when a caller does not pass the parameter. The default must be castable to `data_type`, and it can't reference another parameter or contain a subquery. If you set a default for one parameter, every parameter that follows it must also have a default. |

The following example defines a `discount` parameter and references it in a measure expression:

```yaml
version: 1.1
source: main.default.sales

parameters:
  - name: discount
    data_type: double
    default: 0

fields:
  - name: product
    expr: product

measures:
  - name: discountedSales
    expr: SUM((1 - discount) * amount)
```

## Filter

A filter in the YAML definition applies to all queries that reference the metric view. Write filters as SQL boolean expressions.

```yaml
# Single condition filter
filter: o_orderdate > '2024-01-01'

# Multiple conditions with AND
filter: o_orderdate > '2024-01-01' AND o_orderstatus = 'F'

# Multiple conditions with OR
filter: o_orderpriority = '1-URGENT' OR o_orderpriority = '2-HIGH'

# Complex filter with IN clause
filter: o_orderstatus IN ('F', 'P') AND o_orderdate >= '2024-01-01'

# Filter with NOT
filter: o_orderstatus != 'O' AND o_totalprice > 1000.00

# Filter with LIKE pattern matching
filter: o_comment LIKE '%express%' AND o_orderdate > '2024-01-01'
```
