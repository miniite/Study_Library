---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/10_Quick_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - Quick reference

[← Complete examples](<09_Complete_examples.md>) · [overview ↑](<_index.md>) · section 10/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Required root properties

- `schema`: `user-defined-operator-v0.1.0`
- `name`: Display name
- `id`: Unique identifier
- `description`: What the operator does
- `config`: JSON Schema object
- `type`: `uc-udf`, `uc-udtf`, or `python-run-function`
- `version`: Author-defined version string

### Optional root properties

- `ports`: Input and output port definitions
- `run_function`: Inline Python code (`python-run-function` only)
- `environment`: Python environment and dependencies (`python-run-function` only)

### Config property data types

`string` | `boolean` | `number` | `integer` | `array` | `object`

### UI widgets

`input` | `textarea` | `checkbox` | `toggle` | `number` | `slider` | `select` | `multi-select` | `expression`

### Options sources

`static` (fixed values) | `inputColumns` (from input port)

### Format values

`expression` | `table_source` | `file_source` | `column_expressions` | `sort_expressions` | `aggregation_expressions` | `ai_function_expressions` | `is_preview` | `string[]`
