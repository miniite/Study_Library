---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/08_Bulk_import_fields_and_measures_wi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Bulk-import fields and measures with wildcards

[← Derive column names from expressions](<07_Derive_column_names_from_expressio.md>) · [Window measures →](<09_Window_measures.md>) · section 8/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** Databricks Runtime 18.2 and above with YAML specification 1.1

In a `fields` or `measures` definition, you can use a wildcard (`*`) in the `expr` field to import all columns from the source or a joined table without listing each one. This is useful when you want a metric view to expose every column from an upstream asset, similar to `SELECT *` in a standard view. Azure Databricks expands the wildcard to concrete columns when you create or replace the metric view, and derives each column name from the source column name.

Like explicit column definitions, wildcard expressions are expanded when you create the metric view. To pick up columns added to the source later, recreate the metric view with `CREATE OR REPLACE` or `ALTER`.

Wildcards support the following forms:

| Syntax | Description |
| --- | --- |
| `source.*` | Import all columns from the metric view source. |
| `<join>.*` | Import all columns from a joined table, referenced by its join name. Nested joins use the full dot-path, such as `customer.nation.*`. |
| `<target>.* EXCEPT (col1, col2, ...)` | Import all columns from the target except those listed. |
| `<target>.<struct>.*` | Expand the fields of a `STRUCT` column into separate columns. |

The following rules apply to wildcard expressions:

- Omit the `name` field. Azure Databricks derives column names from the source, so `name` isn't allowed on a wildcard expression.
- Semantic metadata isn't allowed on a wildcard expression. Don't set `comment`, `display_name`, `format`, or `synonyms` on a wildcard. To add metadata to a specific column, exclude it from the wildcard with `EXCEPT` and define it explicitly.
- In a `measures` definition, a wildcard imports measures only from a metric view source. Base tables have no measures, so a wildcard expands to no measures when the source is a base table.
- You can't reference a wildcard-imported column by its derived name in a later `fields` or `measures` expression. Reference the source column with its full path instead.

### Resolve name collisions

When you import columns from more than one source with a wildcard, columns that share a name (such as `id` or `date`) collide and cause an error when you save the definition. To resolve a collision, exclude the column from each wildcard with `EXCEPT`, then define it explicitly with a unique name:

```yaml
fields:
  - expr: source.* EXCEPT (id)
  - expr: customer.* EXCEPT (id)
  - name: source_id
    expr: source.id
  - name: customer_id
    expr: customer.id
```

### Wildcard example

The following definition imports all columns from the source and from a joined table, excludes two columns, and defines one column explicitly to add metadata:

```yaml
version: 1.1
source: samples.tpch.orders

joins:
  - name: customer
    source: samples.tpch.customer
    on: source.o_custkey = customer.c_custkey
    joins:
      - name: nation
        source: samples.tpch.nation
        on: customer.c_nationkey = nation.n_nationkey

fields:
  # Import all columns from the source
  - expr: source.*

  # Import all columns from a joined table, excluding two
  - expr: customer.nation.* EXCEPT (n_name, n_comment)

  # Define a specific column explicitly to add metadata
  - name: nation_name
    expr: customer.nation.n_name
    comment: "Customer's nation"
    display_name: 'Nation Name'
```
