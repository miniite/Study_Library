---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets/04_Use_widget_values_in_Spark_SQL_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets - Use widget values in Spark SQL and SQL Warehouse

[← Create widgets with SQL, Python, R, and Scala](<03_Create_widgets_with_SQL_Python_R_a.md>) · [Use widget values in DDL string clauses →](<05_Use_widget_values_in_DDL_string_cl.md>) · section 4/6 of [Databricks widgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Spark SQL and SQL Warehouse access widget values using [parameter markers](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameter-marker). Parameter markers protect your code from SQL injection attacks by clearly separating provided values from the SQL statements.

Parameter markers for widgets is available in Databricks Runtime 15.2 and above. Previous versions of Databricks Runtime should use the old [syntax for Databricks Runtime 15.1 and below](<../legacy_widgets.md>).

You can access widgets defined in any language from Spark SQL while executing notebooks interactively. Consider the following workflow:

1. Create a dropdown widget of all databases in the current catalog:

   ```python
   dbutils.widgets.dropdown("database", "default", [database[0] for database in spark.catalog.listDatabases()])
   ```
2. Create a text widget to manually specify a table name:

   ```python
   dbutils.widgets.text("table", "")
   ```
3. Run a SQL query to see all tables in a database (selected from the dropdown list):

   ```sql
   SHOW TABLES IN IDENTIFIER(:database)
   ```

   Note

   You must use the SQL `IDENTIFIER()` clause to parse strings as object identifiers such names for databases, tables, views, functions, columns, and fields.
4. Manually enter a table name into the `table` widget.
5. Create a text widget to specify a filter value:

   ```python
   dbutils.widgets.text("filter_value", "")
   ```
6. Preview the contents of a table without needing to edit the contents of the query:

   ```sql
   SELECT *
   FROM IDENTIFIER(:database || '.' || :table)
   WHERE col == :filter_value
   LIMIT 100
   ```
