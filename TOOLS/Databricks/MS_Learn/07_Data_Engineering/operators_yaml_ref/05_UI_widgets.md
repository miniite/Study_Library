---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/05_UI_widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - UI widgets

[← Format values](<04_Format_values.md>) · [Options sources →](<06_Options_sources.md>) · section 5/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Widgets customize how a config field renders in the Lakeflow Designer interface. Define widgets in the `x-ui` property on each config property. If you omit the widget, Lakeflow Designer uses a default widget based on the data type.

| Widget | Data type | Description |
| --- | --- | --- |
| `input` | string | Single-line text input. |
| `textarea` | string | Multi-line text area. Supports optional `rows` property. |
| `checkbox` | boolean | Standard checkbox. |
| `toggle` | boolean | Toggle switch. |
| `number` | number/integer | Numeric input with optional constraints. |
| `slider` | number/integer | Visual slider for numeric ranges. Supports optional `step` property. |
| `select` | string | Single-select dropdown. Requires `optionsSource`. |
| `multi-select` | array | Multi-select dropdown. Requires `optionsSource`. |
| `expression` | string | Column/expression selector. Requires `port`. |

### `input`

Single-line text input field.

```yaml
api_endpoint:
  type: string
  title: API Endpoint
  x-ui:
    widget: input
```

### `textarea`

Multi-line text area for longer content. Supports an optional `rows` property to control the height.

```yaml
message_body:
  type: string
  title: Message Body
  x-ui:
    widget: textarea
    rows: 4
```

### `checkbox`

Standard checkbox for Boolean values.

```yaml
send_notification:
  type: boolean
  title: Send Notification
  default: false
  x-ui:
    widget: checkbox
```

### `toggle`

Toggle switch for Boolean values.

```yaml
enable_logging:
  type: boolean
  title: Enable Logging
  default: true
  x-ui:
    widget: toggle
```

### `number`

Numeric input field. Use `minimum` and `maximum` on the property itself to constrain the range.

```yaml
num_clusters:
  type: number
  title: Number of Clusters
  default: 3
  minimum: 1
  maximum: 100
  x-ui:
    widget: number
```

### `slider`

Visual slider for selecting numeric values within a range. Use `minimum` and `maximum` on the property to set the range, and `step` in `x-ui` to control the increment.

```yaml
confidence_threshold:
  type: number
  title: Confidence Threshold
  default: 0.8
  minimum: 0
  maximum: 1
  x-ui:
    widget: slider
    step: 0.05
```

### `select`

Single-select dropdown. Requires an `optionsSource` to define where the dropdown values come from. See [Options sources](#options-source).

```yaml
aggregation_type:
  type: string
  title: Aggregation Type
  x-ui:
    widget: select
    optionsSource:
      type: static
      values: ['sum', 'avg', 'min', 'max', 'count']
```

### `multi-select`

Multi-select dropdown for choosing multiple values. Use `type: array` with `items: { type: string }` on the property. Requires an `optionsSource`. See [Options sources](#options-source).

```yaml
feature_columns:
  type: array
  title: Feature Columns
  items:
    type: string
  x-ui:
    widget: multi-select
    optionsSource:
      type: inputColumns
      port: input_data
```

### `expression`

Column/expression selector that lets users pick a column from input data or write a custom SQL expression. Set `format: expression` on the property and specify the input `port` in `x-ui`. This is useful:

- When the user should select a column from the input data.
- When the user might want to write a custom SQL expression.
- For parameters that reference dynamic data in the pipeline.

```yaml
amount:
  type: string
  title: Amount
  format: expression
  x-ui:
    widget: expression
    port: input_data
```
