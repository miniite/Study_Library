---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/02_Source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Source

[← Edit YAML in the metric view editor + Top-level YAML fields](<01_Edit_YAML_in_the_metric_view_edito.md>) · [Parameters →](<03_Parameters.md>) · section 2/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `source` field specifies the data source for the metric view. Supported sources include tables, views, metric views, and SQL queries. Composability applies across metric views. When using a metric view as a source, you can reference its fields and measures in the new metric view. See [Composability](<../advanced_techniques/14_Composability.md#composability>).

### Table-like asset source

Reference a table-like asset using its three-part name:

```yaml
source: catalog.schema.source_table
```

### SQL query source

To use a SQL query, write the query text directly in the YAML:

```yaml
source: SELECT * FROM samples.tpch.orders o
  LEFT JOIN samples.tpch.customer c
  ON o.o_custkey = c.c_custkey
```

Note

When using a SQL query as a source with a `JOIN` clause, set primary and foreign key constraints on underlying tables and use the `RELY` option for optimal query performance. For more information, see [Declare primary key, foreign key, and unique constraints](<../../21_Tables/constraints.md#pk-fk>) and [Query optimization using primary key and unique constraints](<../../09_Data_warehousing/query_optimization_constraints.md>).
