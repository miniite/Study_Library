---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/08_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - `environment`

[← `run_function`](<07_run_function.md>) · [Complete examples →](<09_Complete_examples.md>) · section 8/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `environment` property specifies the Python environment for `python-run-function` operators. Use it to pin the environment version and declare pip dependencies.

```yaml
environment:
  environment_version: '4'
  dependencies:
    - 'scikit-learn>=1.3'
    - 'pandas>=2.0'
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `environment_version` | string | No | The serverless environment version, which sets the base Python runtime and preinstalled libraries. For the available versions, see [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). For example, `"4"`. |
| `dependencies` | array of strings | No | List of pip dependency specifiers. Each entry follows standard pip syntax (for example, `"pandas>=2.0"`). |
