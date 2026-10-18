---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/07_Derive_column_names_from_expressio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Derive column names from expressions

[← Measures](<06_Measures.md>) · [Bulk-import fields and measures with wildcards →](<08_Bulk_import_fields_and_measures_wi.md>) · section 7/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** Databricks SQL and Databricks Runtime 19 and above

If you omit `name` from a field or measure definition, Azure Databricks derives the column name from `expr`. For complex expressions, use an explicit name to make the column easier to query. For example, add `name: total_revenue` to the measure definition to query it as `MEASURE(total_revenue)` instead of `` MEASURE(`SUM(o_totalprice)`) ``.

The following rules determine the name:

- A direct column reference uses its final identifier. For example, `source.o_orderstatus` produces `o_orderstatus`.
- A `CAST` directly around a column reference retains that identifier. For example, `CAST(source.o_totalprice AS BIGINT)` produces `o_totalprice`.
- Other expressions use an expression-derived name. For example, `SUM(o_totalprice)` produces `SUM(o_totalprice)`. The name preserves function and identifier casing and removes whitespace between expression tokens. For example, `SUM(a + b)` produces `SUM(a+b)`.

Unlike wildcard-imported names, derived names can be referenced in later field or measure expressions. Reference a field as `o_orderstatus` and a measure as `` MEASURE(`SUM(o_totalprice)`) ``.

The following definition omits names for one field and one measure:

```yaml
version: 1.1
source: samples.tpch.orders

fields:
  - expr: source.o_orderstatus

measures:
  - expr: SUM(o_totalprice)
```

If you create a metric view named `orders_metrics` with this definition, use `DESCRIBE TABLE` to inspect its column names:

```sql
DESCRIBE TABLE orders_metrics;
```

Enclose derived names that contain punctuation in backticks when you query them:

```sql
SELECT o_orderstatus, MEASURE(`SUM(o_totalprice)`)
FROM orders_metrics
GROUP BY o_orderstatus;
```

Names must be unique across fields and measures, ignoring case. If derived names collide, specify explicit, unique names. An explicitly empty `name` is invalid.
