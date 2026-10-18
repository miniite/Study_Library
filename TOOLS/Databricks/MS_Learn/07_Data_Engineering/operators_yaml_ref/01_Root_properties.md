---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/01_Root_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - Root properties

[← overview](<_index.md>) · [Ports →](<02_Ports.md>) · section 1/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every operator YAML file starts with a set of root properties that identify the operator and define its behavior. The following example shows the general structure:

```yaml
schema: user-defined-operator-v0.1.0
type: python-run-function
name: My Operator
id: my_operator
version: '1.0.0'
description: >
  What this operator does.
  Can be multiple lines.
config:
  type: object
  properties:
    my_field:
      type: string
      title: My Field
      description: Help text
ports:
  input:
    - name: data
      title: Input Data
  output:
    - name: out
      title: Output
run_function:
  type: inline
  code: |
    def run(config, inputs, spark):
        return {"out": inputs["data"]}
environment:
  environment_version: '4'
  dependencies:
    - 'pandas>=2.0'
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `schema` | string | **Yes** | Schema identifier. Must be `user-defined-operator-v0.1.0`. |
| `type` | string | **Yes** | Type of operator: `uc-udf`, `uc-udtf`, or `python-run-function`. |
| `name` | string | **Yes** | Display name for the operator. Keep it short to fit the Lakeflow Designer UI. Minimum length of 1 character. |
| `id` | string | **Yes** | Unique identifier for the operator type. Minimum length of 1 character. Consider using namespaces (such as `finance.` or `ml.`) to categorize operators. |
| `description` | string | **Yes** | Detailed description of what the operator does. Shown to users in the UI. Use YAML multi-line syntax (`>`) for longer descriptions. |
| `config` | object | **Yes** | JSON Schema object that defines configuration fields. See [Config](#config). |
| `ports` | object | No | Input and output port definitions. See [Ports](#ports). |
| `version` | string | **Yes** | Version string (for example, `"1.0.0"`). Use this to track your own operator releases. |
| `run_function` | object | No | Inline Python code for `python-run-function` operators. See [`run_function`](#run-function). |
| `environment` | object | No | Python environment configuration, including dependencies. See [`environment`](#environment). |
