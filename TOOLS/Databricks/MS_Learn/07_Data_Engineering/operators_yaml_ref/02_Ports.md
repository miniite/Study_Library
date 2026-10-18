---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/02_Ports"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - Ports

[← Root properties](<01_Root_properties.md>) · [Config →](<03_Config.md>) · section 2/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ports define how your operator connects to other operators in the pipeline. The `ports` object contains `input` and `output` arrays.

```yaml
ports:
  input:
    - name: input_data
      title: Input Data
      mime: application/vnd.databricks.dataframe
      allowMultiple: true
      required: true
  output:
    - name: out
      title: Output
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | **Yes** | Unique identifier for the port. Used in connections and config references. |
| `title` | string | No | Human-readable label displayed in the UI. |
| `mime` | string | No | MIME type for the port data. For example, `application/vnd.databricks.dataframe`. |
| `allowMultiple` | boolean | No | If `true`, the port accepts multiple incoming connections. Defaults to `false`, where the port accepts a single connection and wiring a new source replaces the existing one. |
| `required` | boolean | No | If `false`, the port is optional. Default: `true`. |

Only the documented port properties are accepted. Unknown keys (such as the legacy `label` field) are rejected by schema validation.

### Port examples

**UDF with input and output ports:**

```yaml
ports:
  input:
    - name: in
      title: Input Data
  output:
    - name: out
      title: Output
```

**UDTF with input and output ports:**

```yaml
ports:
  input:
    - name: input_data
      title: Input Data
  output:
    - name: clustered_data
      title: Clustered Results
```

**python-run-function with multiple inputs and an optional port:**

```yaml
ports:
  input:
    - name: main_data
      title: Main Data
    - name: reference_data
      title: Reference Table
      required: false
  output:
    - name: joined_output
      title: Joined Output
```
