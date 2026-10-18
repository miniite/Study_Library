---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/06_Options_sources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - Options sources

[← UI widgets](<05_UI_widgets.md>) · [`run_function` →](<07_run_function.md>) · section 6/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For `select` and `multi-select` widgets, you must define where the dropdown options come from using `optionsSource`. There are two sources: `static` (a fixed list defined in the YAML) and `inputColumns` (column names from an input port).

### Static options

A fixed list of values defined in the YAML.

```yaml
optionsSource:
  type: static
  values: ['option1', 'option2', 'option3']
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | **Yes** | Must be `static`. |
| `values` | array | **Yes** | Array of string values for the dropdown. |

### Input columns

Dynamically populates the dropdown with column names from an input port.

```yaml
optionsSource:
  type: inputColumns
  port: input_data
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | **Yes** | Must be `inputColumns`. |
| `port` | string | **Yes** | Name of the input port to get column names from. Must match the `name` of one of your defined input ports. |
