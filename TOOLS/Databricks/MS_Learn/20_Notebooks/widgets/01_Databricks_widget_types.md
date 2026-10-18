---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets/01_Databricks_widget_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets - Databricks widget types

[← overview](<_index.md>) · [Create widgets using the UI →](<02_Create_widgets_using_the_UI.md>) · section 1/6 of [Databricks widgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are 4 types of widgets:

- `text`: Input a value in a text box.
- `dropdown`: Select a value from a list of provided values.
- `combobox`: Combination of text and dropdown. Select a value from a provided list or input one in the text box.
- `multiselect`: Select one or more values from a list of provided values.

Widget dropdowns and text boxes appear immediately following the notebook toolbar. Widgets only accept string values.

![Widget in header](<../../_media/widget_dropdown_59d4df_b21f2e.png>)

## Create widgets

This section shows you how to create widgets using the UI or programmatically using either SQL magics or the widget API for Python, Scala, and R.

Tip

Tell [Genie Code](<../../11_Genie/genie_code.md>) to do this for you:

```
Create a new notebook that queries @samples.nyctaxi.trips and displays a bar chart showing the average fare amount by trip distance, grouped by the pickup zip code.
```
