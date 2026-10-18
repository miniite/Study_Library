---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_all_ui_widgets/03_Step_2_Create_the_YAML_configurati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-all-ui-widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: All UI widgets demo - Step 2: Create the YAML configuration

[← Step 1: Write and test the Python function](<02_Step_1_Write_and_test_the_Python_f.md>) · [Step 3: Create the Unity Catalog function →](<04_Step_3_Create_the_Unity_Catalog_fu.md>) · section 3/4 of [Tutorial: All UI widgets demo](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Build a Python UDF operator for Lakeflow Designer that uses every UI widget in the user-defined operator schema, then reuse it as a template for your own.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-all-ui-widgets](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-all-ui-widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The YAML configuration defines how the operator appears in Lakeflow Designer. This example demonstrates every available widget type:

```yaml
schema: user-defined-operator-v0.1.0
type: uc-udf
name: All Widgets Demo
id: demo.all_widgets
version: '1.0.0'
description: >
  A demonstration UDF that showcases all available UI widgets.
config:
  type: object
  properties:
    # ============================================
    # EXPRESSION WIDGET
    # ============================================
    expression_widget_value:
      type: string
      format: expression
      title: 1. Expression (Column Picker)
      examples:
        - 'Select a column or enter an expression'
      x-ui:
        widget: expression
        port: in

    # ============================================
    # INPUT WIDGET (single-line text)
    # ============================================
    input_widget_value:
      type: string
      title: 2. Text Input (Single Line)
      default: default text
      examples:
        - 'Enter a single line of text'
      x-ui:
        widget: input

    # ============================================
    # TEXTAREA WIDGET (multi-line text)
    # ============================================
    textarea_widget_value:
      type: string
      title: 3. Text Area (Multi-Line)
      default: Sample text
      examples:
        - 'Enter multiple lines of text here...'
      x-ui:
        widget: textarea
        rows: 3

    # ============================================
    # CHECKBOX WIDGET (boolean)
    # ============================================
    checkbox_widget_value:
      type: boolean
      title: 4. Checkbox Option
      default: true
      x-ui:
        widget: checkbox

    # ============================================
    # TOGGLE WIDGET (boolean switch)
    # ============================================
    toggle_widget_value:
      type: boolean
      title: 5. Toggle Switch
      default: false
      x-ui:
        widget: toggle

    # ============================================
    # NUMBER WIDGET (numeric input with min/max)
    # ============================================
    number_widget_value:
      type: number
      title: 6. Number Input
      default: 50
      minimum: 0
      maximum: 100
      examples:
        - 'Enter a number (0-100)'
      x-ui:
        widget: number

    # ============================================
    # SLIDER WIDGET (numeric slider)
    # ============================================
    slider_widget_value:
      type: number
      title: 7. Slider Value
      default: 50
      minimum: 0
      maximum: 100
      x-ui:
        widget: slider
        step: 5

    # ============================================
    # SELECT WIDGET with STATIC options
    # ============================================
    select_static_widget_value:
      type: string
      title: 8. Select (Static Options)
      default: option_a
      examples:
        - 'Choose an option'
      x-ui:
        widget: select
        optionsSource:
          type: static
          values:
            - option_a
            - option_b
            - option_c

    # ============================================
    # SELECT WIDGET with INPUT COLUMNS options
    # ============================================
    select_columns_widget_value:
      type: string
      title: 9. Select (From Input Columns)
      examples:
        - 'Select a column from input'
      x-ui:
        widget: select
        optionsSource:
          type: inputColumns
          port: in

    # ============================================
    # MULTI-SELECT WIDGET with STATIC options
    # ============================================
    multiselect_static_widget_value:
      type: array
      items:
        type: string
      title: 10. Multi-Select (Static Options)
      default:
        - tag1
        - tag2
      examples:
        - 'Select one or more tags'
      x-ui:
        widget: multi-select
        optionsSource:
          type: static
          values:
            - tag1
            - tag2
            - tag3
            - tag4
            - tag5

    # ============================================
    # MULTI-SELECT WIDGET with INPUT COLUMNS options
    # ============================================
    multiselect_columns_widget_value:
      type: array
      items:
        type: string
      title: 11. Multi-Select (From Input Columns)
      examples:
        - 'Select one or more columns'
      x-ui:
        widget: multi-select
        optionsSource:
          type: inputColumns
          port: in

  required:
    - expression_widget_value
  additionalProperties: false
ports:
  input:
    - name: in
      title: Input Data
  output:
    - name: out
      title: Output
```

### Schema highlights

| Config Key | Widget | Data Type | Purpose |
| --- | --- | --- | --- |
| `expression_widget_value` | `expression` | expression | Pick a column or expression from input data. |
| `input_widget_value` | `input` | string | Single-line text entry. |
| `textarea_widget_value` | `textarea` | string | Multi-line text entry. |
| `checkbox_widget_value` | `checkbox` | Boolean | Boolean checkbox. |
| `toggle_widget_value` | `toggle` | Boolean | Boolean toggle switch. |
| `number_widget_value` | `number` | number | Numeric input with min/max validation. |
| `slider_widget_value` | `slider` | number | Numeric slider with step increments. |
| `select_static_widget_value` | `select` | string | Dropdown with hardcoded options. |
| `select_columns_widget_value` | `select` | string | Dropdown populated from input columns. |
| `multiselect_static_widget_value` | `multi-select` | string[] | Multi-select with hardcoded options. |
| `multiselect_columns_widget_value` | `multi-select` | string[] | Multi-select populated from input columns. |

### Options source types

For `select` and `multi-select` widgets, you must specify an `optionsSource`:

**Static options**: Fixed list of values:

```yaml
optionsSource:
  type: static
  values:
    - value1
    - value2
    - value3
```

**Input columns**: Dynamic list from input port columns:

```yaml
optionsSource:
  type: inputColumns
  port: in
```

See the [User-defined operator YAML reference](<../operators_yaml_ref/_index.md>) for a comprehensive guide to all available properties, data types, widgets, and options.
