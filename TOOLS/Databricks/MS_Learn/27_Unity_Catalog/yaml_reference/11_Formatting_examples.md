---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/11_Formatting_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Formatting examples

[← Materialization](<10_Materialization.md>) · [Upgrade to YAML 1.1 →](<12_Upgrade_to_YAML_1_1.md>) · section 11/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following examples to learn how to format YAML correctly in common scenarios.

### Reference a column name

The following examples show how to format column references depending on the characters they contain.

#### No spaces

Source column: `revenue`

```yaml
expr: "revenue"
expr: 'revenue'
expr: revenue
```

Use double quotes, single quotes, or no quotes around the column name.

#### Column name with spaces

Source column: `` `First Name` ``

```yaml
expr: '`First Name`'
```

Use backticks to escape spaces. Enclose the entire expression in double quotes.

#### Column names with spaces in a SQL expression

Source columns: `` `First Name` ``, `` `Last Name` ``

```yaml
expr: CONCAT(`First Name`, ' ', `Last Name`)
```

If the expression doesn't start with a backtick, double quotes are not required.

#### Column name containing quotes

Source column: `"name"`

```yaml
expr: '`"name"`'
```

Use backticks to escape the double quotes in the column name. Enclose the expression in single quotes.

### Expressions with colons

```yaml
expr: "CASE WHEN `Customer Tier` = 'Enterprise: Premium' THEN 1 ELSE 0 END"
```

Note

YAML interprets unquoted colons as key-value separators. Always use double quotes around expressions that include colons.

### Multi-line expressions

```yaml
expr: |
  CASE WHEN
    revenue > 100 THEN 'High'
  ELSE 'Low'
  END
```

Note

Use the `|` block scalar after `expr:` for multiline expressions. All lines must be indented at least two spaces beyond the `expr` key for correct parsing.
