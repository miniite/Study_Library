---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/widgets/05_Use_widget_values_in_DDL_string_cl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks widgets - Use widget values in DDL string clauses

[← Use widget values in Spark SQL and SQL Warehouse](<04_Use_widget_values_in_Spark_SQL_and.md>) · [Configure widget settings →](<06_Configure_widget_settings.md>) · section 5/6 of [Databricks widgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Add parameters to Databricks notebooks and dashboards with input widgets. Create text, dropdown, combobox, and multiselect widgets through the UI or widget API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some DDL clauses, such as the `LOCATION` clause in `CREATE TABLE`, accept string literals rather than identifiers. You cannot use the `IDENTIFIER()` clause for these clauses.

**Applies to:** Databricks Runtime ![check marked yes](<../../_media/check_b125d0_a9c719.png>) 18.0 and above

In Databricks Runtime 18.0 and above, you can use widgets directly in these clauses:

```sql
CREATE EXTERNAL TABLE my_table USING DELTA LOCATION :path
```

**Applies to:** Databricks Runtime ![check marked yes](<../../_media/check_b125d0_a9c719.png>) 14.3 to 17.3 LTS

In earlier versions, use [EXECUTE IMMEDIATE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-execute-immediate) to construct the statement dynamically. For example, if you have a widget named `path`:

```sql
DECLARE table_location STRING;
SET VARIABLE table_location = CONCAT('abfss://container@account.dfs.core.windows.net/', :path);
EXECUTE IMMEDIATE 'CREATE EXTERNAL TABLE my_table USING DELTA LOCATION \'' || table_location || '\'';
```

Note

You cannot embed a parameter marker inside a string literal (for example, `'abfss://:widget...'`). Instead, pass the entire string as a single parameter, or build the full string in a variable using `CONCAT()` and then pass it to `EXECUTE IMMEDIATE`.

For more information about using parameter markers in DDL statements, see [Parameter markers in DDL string clauses](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameter-marker#parameter-markers-in-ddl-string-clauses).
