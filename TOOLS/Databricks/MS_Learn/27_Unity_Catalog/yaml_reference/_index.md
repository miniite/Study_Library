---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference

**Learn page, split into 12 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric view definitions use standard YAML syntax to declare the source, joins, fields, measures, filters, window measures, and materialization. The following sections document the complete grammar for each.

For minimum runtime and YAML specification version requirements for each feature, see [Metric view feature availability](<../feature_availability.md>).

See [YAML Specification 1.2.2](https://yaml.org/spec/1.2.2/) documentation to learn more about YAML specifications.

## Sections (read in order)

1. [Edit YAML in the metric view editor + Top-level YAML fields](<01_Edit_YAML_in_the_metric_view_edito.md>)
2. [Source](<02_Source.md>)
3. [Parameters](<03_Parameters.md>)
4. [Joins](<04_Joins.md>)
5. [Fields](<05_Fields.md>)
6. [Measures](<06_Measures.md>)
7. [Derive column names from expressions](<07_Derive_column_names_from_expressio.md>)
8. [Bulk-import fields and measures with wildcards](<08_Bulk_import_fields_and_measures_wi.md>)
9. [Window measures](<09_Window_measures.md>)
10. [Materialization](<10_Materialization.md>)
11. [Formatting examples](<11_Formatting_examples.md>)
12. [Upgrade to YAML 1.1](<12_Upgrade_to_YAML_1_1.md>)
