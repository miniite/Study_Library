---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference

**Learn page, split into 10 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

User-defined operators in Lakeflow Designer are defined in YAML. All operator types (`uc-udf`, `uc-udtf`, and `python-run-function`) use the `user-defined-operator-v0.1.0` schema, which defines configuration fields using the JSON Schema format.

For information about how to build user-defined operators, see [User-defined operators in Lakeflow Designer](<../user_operators/_index.md>).

## Sections (read in order)

1. [Root properties](<01_Root_properties.md>)
2. [Ports](<02_Ports.md>)
3. [Config](<03_Config.md>)
4. [Format values](<04_Format_values.md>)
5. [UI widgets](<05_UI_widgets.md>)
6. [Options sources](<06_Options_sources.md>)
7. [`run_function`](<07_run_function.md>)
8. [`environment`](<08_environment.md>)
9. [Complete examples](<09_Complete_examples.md>)
10. [Quick reference](<10_Quick_reference.md>)
