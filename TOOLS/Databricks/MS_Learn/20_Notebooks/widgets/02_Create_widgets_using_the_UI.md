---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets/02_Create_widgets_using_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets - Create widgets using the UI

[← Databricks widget types](<01_Databricks_widget_types.md>) · [Create widgets with SQL, Python, R, and Scala →](<03_Create_widgets_with_SQL_Python_R_a.md>) · section 2/6 of [Databricks widgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a widget using the notebook UI. If you are connected to a SQL warehouse, this is the only way you can create widgets. Select **Edit > Add parameter**.

To edit the **widget settings**, click the gear icon.

![widget kebab menu](<../../_media/widget_settings_menu_e8df14_7bcb9a.png>)

In the **widget settings** dialog, you can enter the widget name, optional label, type, parameter type, possible values, and optional default value. In the dialog, **Parameter Name** is the name you use to reference the widget in your code. **Widget Label** is an optional name that appears over the widget in the UI.

![create widget dialog](<../../_media/widget_dialog_f66fd8_c1ddfb.png>)

After you've created a widget, you can hover over the widget name to display a tooltip that describes how to reference the widget.

![widget tooltip](<../../_media/widget_tool_tip_6efbbd_7ea8b2.png>)
