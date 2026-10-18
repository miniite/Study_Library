---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/04_Format_values"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - Format values

[← Config](<03_Config.md>) · [UI widgets →](<05_UI_widgets.md>) · section 4/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `format` field on a config property provides a semantic type hint that tells Lakeflow Designer how to interpret the value. These hints enable specialized UI behavior and validation.

| Format | Description |
| --- | --- |
| `expression` | Column reference or SQL expression. |
| `table_source` | Table source reference. |
| `file_source` | File source reference. |
| `column_expressions` | Column expressions. |
| `sort_expressions` | Sort expressions. |
| `aggregation_expressions` | Aggregation expressions. |
| `ai_function_expressions` | AI function expressions. |
| `is_preview` | Automatic preview mode flag. Lakeflow Designer sets this to `true` during workflow preview. The config property name is arbitrary; only the `format: is_preview` tag matters. Use this to skip side effects like external API calls during preview. |
| `string[]` | String array. |
