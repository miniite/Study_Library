---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets/03_Create_widgets_with_SQL_Python_R_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets - Create widgets with SQL, Python, R, and Scala

[← Create widgets using the UI](<02_Create_widgets_using_the_UI.md>) · [Use widget values in Spark SQL and SQL Warehouse →](<04_Use_widget_values_in_Spark_SQL_and.md>) · section 3/6 of [Databricks widgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Programmatically create widgets in a notebook attached to a compute cluster.

The widget API is designed to be consistent in Scala, Python, and R. The widget API in SQL is slightly different but equivalent to the other languages. You manage widgets through the [Databricks Utilities (`dbutils`) reference](<../../23_Developers/databricks_utils/_index.md>) interface.

- The first argument for all widget types is `name`. This is the name you use to access the widget.
- The second argument is `defaultValue`, the widget's default setting.
- The third argument for all widget types (except `text`) is `choices`, a list of values the widget can take on. This argument is not used for `text` type widgets.
- The last argument is `label`, an optional value for the label shown over the widget text box or dropdown.

### Python

```python
dbutils.widgets.dropdown("state", "CA", ["CA", "IL", "MI", "NY", "OR", "VA"])
```

### Scala

```scala
dbutils.widgets.dropdown("state", "CA", Seq("CA", "IL", "MI", "NY", "OR", "VA"))
```

### R

```r
dbutils.widgets.dropdown("state", "CA",  list("CA", "IL", "MI", "NY", "OR", "VA"))
```

### SQL

```sql
CREATE WIDGET DROPDOWN state DEFAULT "CA" CHOICES SELECT * FROM (VALUES ("CA"), ("IL"), ("MI"), ("NY"), ("OR"), ("VA"))
```

Interact with the widget from the widget panel.

![Interact with widget](<../../_media/widget_state_a7b693_9cb00b.png>)

You can access the current value of the widget or get a mapping of all widgets:

### Python

```python
dbutils.widgets.get("state")

dbutils.widgets.getAll()
```

### Scala

```scala
dbutils.widgets.get("state")

dbutils.widgets.getAll()
```

### R

```r
dbutils.widgets.get("state")
```

### SQL

```sql
SELECT :state
```

Finally, you can remove a widget or all widgets in a notebook:

### Python

```python
dbutils.widgets.remove("state")

dbutils.widgets.removeAll()
```

### Scala

```scala
dbutils.widgets.remove("state")

dbutils.widgets.removeAll()
```

### R

```r
dbutils.widgets.remove("state")

dbutils.widgets.removeAll()
```

### SQL

```sql
REMOVE WIDGET state
```

If you remove a widget, you cannot create one in the same cell. You must create the widget in another cell.
