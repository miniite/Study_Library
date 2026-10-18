---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/basic_modeling/04_Measures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model metric views - Measures

[← Fields](<03_Fields.md>) · [Work with joins →](<05_Work_with_joins.md>) · section 4/6 of [Model metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Define the core components of a Unity Catalog metric view: sources, fields, measures, filters, and joins, so every user reports the same value for each KPI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Measures are expressions that produce results without a pre-determined level of aggregation. They must be expressed using aggregate functions. To reference a measure in a query, use the [`MEASURE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/measure) function. Measures can reference base columns in the source data, earlier-defined fields, or earlier-defined measures. A measure supports the following components:

- `name`: Optional on Databricks Runtime 19 and above. The alias of the measure. If omitted, Azure Databricks derives the name from `expr`.
- `expr`: Required. An aggregate SQL expression that can include SQL aggregate functions.

On Databricks Runtime 19 and above, `expr: SUM(o_totalprice)` produces the name `SUM(o_totalprice)`. See [Derive column names from expressions](<../yaml_reference/_index.md>) for naming rules and query examples.

The following example demonstrates common measure patterns for analyzing order and revenue data. These examples use the TPC-H orders table, which contains sales transaction data including order prices (`o_totalprice`), customer identifiers (`o_custkey`), order keys (`o_orderkey`), order dates (`o_orderdate`), and priority levels (`o_orderpriority`):

```yaml
measures:
  # Simple count measure
  - name: Order Count
    expr: COUNT(1)

  # Sum aggregation measure
  - name: Total Revenue
    expr: SUM(o_totalprice)

  # Distinct count measure
  - name: Unique Customers
    expr: COUNT(DISTINCT o_custkey)

  # Calculated measure combining multiple aggregations
  - name: Average Order Value
    expr: SUM(o_totalprice) / COUNT(DISTINCT o_orderkey)

  # Filtered measure with WHERE condition
  - name: High Priority Order Revenue
    expr: SUM(o_totalprice) FILTER (WHERE o_orderpriority = '1-URGENT')

  # Measure using a field
  - name: Average Revenue per Month
    expr: SUM(o_totalprice) / COUNT(DISTINCT DATE_TRUNC('MONTH', o_orderdate))
```

See [Aggregate functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#aggregate-functions) for a list of aggregate functions.

## Apply filters

A filter applies to all queries that reference the metric view. To define a filter in the UI, see [Step 3: Define a filter](<../create/_index.md>).

To define a filter in the YAML definition, write a Boolean expression. The following example shows common filter patterns:

```yaml
# Single condition
filter: o_orderdate > '2024-01-01'

# Multiple conditions
filter: o_orderdate > '2024-01-01' AND o_orderstatus = 'F'

# IN clause
filter: o_orderstatus IN ('F', 'P') AND o_orderdate >= '2024-01-01'
```
