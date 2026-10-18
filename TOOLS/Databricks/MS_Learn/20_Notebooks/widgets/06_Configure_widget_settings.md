---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets/06_Configure_widget_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets - Configure widget settings

[← Use widget values in DDL string clauses](<05_Use_widget_values_in_DDL_string_cl.md>) · [overview ↑](<_index.md>) · section 6/6 of [Databricks widgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure the behavior of widgets when a new value is selected, whether the widget panel is always pinned to the top of the notebook, and change the layout of widgets in the notebook.

1. Click the ![gear icon](<../../_media/gear_ba01cd_500f03.png>) icon at the right end of the Widget panel.
2. In the pop-up Widget Panel Settings dialog, choose the widget's execution behavior.

   ![Widget settings](<../../_media/widget_settings_24e560_244f56.png>)

   - **Run Notebook**: Reruns the entire notebook every time you select a new value.
   - **Run Accessed Commands**: Reruns only cells that retrieve the values for that particular widget every time you select a new value. This is the default setting when you create a widget. SQL cells are not rerun in this configuration.
   - **Do Nothing**: Does not rerun anything when you select a new value.
3. To pin the widgets to the top of the notebook or to place the widgets above the first cell, click ![pin icon](<../../_media/pin_9aebac_756b5c.png>). The setting is saved on a per-user basis. Click the thumbtack icon again to reset to the default behavior.
4. If you have CAN MANAGE permission for notebooks, you can configure the widget layout by clicking ![edit icon](<../../_media/edit_84ca39_4ffbc4.png>). Each widget's order and size can be customized. To save or dismiss your changes, click ![accept and cancel icons](<../../_media/checkbox_4de4b0_54ab89.png>).

   The widget layout is saved with the notebook. If you change the widget layout from the default configuration, new widgets are not added alphabetically.
5. To reset the widget layout to a default order and size, click ![gear icon](<../../_media/gear_ba01cd_500f03.png>) to open the **Widget Panel Settings** dialog and then click **Reset Layout**. The `removeAll()` command does not reset the widget layout.

## Databricks widgets in dashboards

When you create a dashboard from a notebook with input widgets, all the widgets display at the top. In presentation mode, every time you update the value of a widget, you can click the **Update** button to re-run the notebook and update your dashboard with new values.

![Dashboard with widgets](<../../_media/widget_dashboard2_057283_d72228.png>)

## Use Databricks widgets with %run

If you [run a notebook](<../notebook_workflows/_index.md>) that contains widgets, the specified notebook is run with the widget's default values.

If the notebook is attached to a cluster (not a SQL warehouse), you can also pass values to widgets. For example:

```bash
%run /path/to/notebook $X="10" $Y="1"
```

This example runs the specified notebook and passes `10` into widget X and `1` into widget Y.

## Limitations

See [Known limitations of Databricks notebooks](<../notebook_limitations.md>) for more information.
