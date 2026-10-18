---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/03_Config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - Config

[← Ports](<02_Ports.md>) · [Format values →](<04_Format_values.md>) · section 3/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `config` field is a JSON Schema object. You define each configuration field as a property within the schema. This format gives you access to standard JSON Schema validation features like `enum`, `minimum`, `maximum`, and `examples`.

The `config` object must have `type: object` and a `properties` map. You can optionally include `required` (an array of required property names) and `additionalProperties`.

```yaml
config:
  type: object
  properties:
    cluster_count:
      type: number
      title: Number of Clusters
      description: How many clusters to create
      default: 3
      minimum: 1
      maximum: 100
    algorithm:
      type: string
      title: Algorithm
      description: Clustering algorithm to use
      enum: ['kmeans', 'dbscan', 'hierarchical']
      default: kmeans
    feature_col:
      type: string
      title: Feature Column
      description: Column to use as input
      format: expression
      x-ui:
        widget: expression
        port: data
  required: [cluster_count, feature_col]
  additionalProperties: false
```

### Config property fields

Each property in the `config.properties` object supports the following standard JSON Schema fields:

| Field | Type | Description |
| --- | --- | --- |
| `type` | string | Data type: `string`, `number`, `integer`, `boolean`, `array`, or `object`. |
| `title` | string | Human-readable label displayed in the UI. |
| `description` | string | Help text shown to users. |
| `default` | any | Default value for the field. |
| `examples` | array | Example values for the field. |
| `enum` | array | Fixed list of allowed values. |
| `format` | string | Semantic type hint. See [Format values](#format-values). |
| `minimum` | number | Minimum allowed value (for `number` and `integer` types). |
| `maximum` | number | Maximum allowed value (for `number` and `integer` types). |
| `items` | object | Schema for array elements (when `type` is `array`). |
| `properties` | object | Nested property definitions (when `type` is `object`). |
| `required` | array | List of required nested property names (when `type` is `object`). |

Other standard JSON Schema fields such as `minLength`, `maxLength`, `pattern`, and `const` are also supported.
