---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_all_ui_widgets/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-all-ui-widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: All UI widgets demo - Overview

[← overview](<_index.md>) · [Step 1: Write and test the Python function →](<02_Step_1_Write_and_test_the_Python_f.md>) · section 1/4 of [Tutorial: All UI widgets demo](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Build a Python UDF operator for Lakeflow Designer that uses every UI widget in the user-defined operator schema, then reuse it as a template for your own.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-all-ui-widgets](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-all-ui-widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This operator is a demonstration UDF that accepts parameters using every available UI widget type. It concatenates all input values into a descriptive string, making it easy to see how each widget passes data to your function.

The available widget types are:

| Widget | Description | Data Type |
| --- | --- | --- |
| `expression` | Column/expression picker from input port | expression |
| `input` | Single-line text input | string |
| `textarea` | Multi-line text area | string |
| `checkbox` | Checkbox toggle | Boolean |
| `toggle` | Switch toggle | Boolean |
| `number` | Number input with min/max | number |
| `slider` | Numeric slider with range | number |
| `select` | Single-select dropdown (static values) | string |
| `select` | Single-select dropdown (from input columns) | string |
| `multi-select` | Multi-select (static values) | string[] |
| `multi-select` | Multi-select (from input columns) | string[] |
