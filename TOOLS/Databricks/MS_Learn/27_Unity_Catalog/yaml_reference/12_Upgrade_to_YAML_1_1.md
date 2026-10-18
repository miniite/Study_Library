---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/12_Upgrade_to_YAML_1_1"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Upgrade to YAML 1.1

[← Formatting examples](<11_Formatting_examples.md>) · [overview ↑](<_index.md>) · section 12/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Upgrading a metric view to YAML specification version 1.1 requires care, because comments are handled differently than in earlier versions.

### Types of comments

- **YAML comments (`#`)**: Inline or single-line comments written directly in the YAML file.
- **Unity Catalog comments**: Comments stored in Unity Catalog for the metric view or its columns. These are separate from YAML comments.

### Upgrade considerations

Select the upgrade path that matches how you want to handle comments in your metric view.

#### Option 1: Preserve YAML comments using notebooks or the SQL editor

If your metric view contains YAML comments (`#`) that you want to keep, use the following steps:

1. Use the `ALTER VIEW` command in a notebook or SQL editor.
2. Copy the original YAML definition into the `$$..$$` section after `AS`. Change the value of `version` to `1.1`.
3. Save the metric view.

```sql
ALTER VIEW metric_view_name AS
$$
# The notebook preserves inline comments
version: 1.1
source: samples.tpch.orders
fields:
- name: order_date # The notebook preserves inline comments
  expr: o_orderdate
measures:
# The notebook preserves commented out definitions
# - name: total_orders
#   expr: COUNT(o_orderid)
- name: total_revenue
  expr: SUM(o_totalprice)
$$
```

Warning

Running `ALTER VIEW` removes Unity Catalog comments unless they are explicitly included in the `comment` fields of the YAML definition. To preserve comments shown in Unity Catalog, see [Option 2](#option-2).

#### Option 2: Preserve Unity Catalog comments

Note

The following guidance applies only when using the `ALTER VIEW` command in a notebook or SQL editor. If you upgrade your metric view to version 1.1 using the YAML editor UI, the YAML editor UI automatically preserves your Unity Catalog comments.

1. Copy all Unity Catalog comments into the appropriate `comment` fields in your YAML definition. Change the value of `version` to `1.1`.
2. Save the metric view.

```sql
ALTER VIEW metric_view_name AS
$$
version: 1.1
source: samples.tpch.orders
comment: "Metric view of order (Updated comment)"

fields:
- name: order_date
  expr: o_orderdate
  comment: "Date of order - Copied from Unity Catalog"

measures:
- name: total_revenue
  expr: SUM(o_totalprice)
  comment: "Total revenue"
$$
```

For YAML specification version history and minimum runtime requirements for each feature, see [Metric view feature availability](<../feature_availability.md>).
