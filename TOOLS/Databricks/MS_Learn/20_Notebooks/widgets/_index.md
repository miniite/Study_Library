---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets)

<!-- explainer:start -->
> **From Microsoft Learn** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Input widgets allow you to add parameters to your notebooks and dashboards. You can add a widget from the Databricks UI or using the widget API. To add or edit a widget, you must have CAN EDIT [permissions on the notebook](<../notebooks_collaborate.md#notebook-permissions>).

If you are running Databricks Runtime 11.3 LTS or above, you can also use [ipywidgets in Databricks notebooks](<../ipywidgets.md>).

Databricks widgets are best for:

- Building a notebook or dashboard that is re-executed with different parameters.
- Quickly exploring results of a single query with different parameters.

To view the documentation for the widget API in Scala, Python, or R, use the following command: `dbutils.widgets.help()`. You can also refer to the [widgets utility (dbutils.widgets) documentation](<../../23_Developers/databricks_utils/_index.md>).

## Sections (read in order)

1. [Databricks widget types](<01_Databricks_widget_types.md>)
2. [Create widgets using the UI](<02_Create_widgets_using_the_UI.md>)
3. [Create widgets with SQL, Python, R, and Scala](<03_Create_widgets_with_SQL_Python_R_a.md>)
4. [Use widget values in Spark SQL and SQL Warehouse](<04_Use_widget_values_in_Spark_SQL_and.md>)
5. [Use widget values in DDL string clauses](<05_Use_widget_values_in_DDL_string_cl.md>)
6. [Configure widget settings](<06_Configure_widget_settings.md>)
