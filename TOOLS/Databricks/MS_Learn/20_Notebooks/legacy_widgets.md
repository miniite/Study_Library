---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/legacy_widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/legacy-widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy notebook widgets: ${param}

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/legacy-widgets)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the deprecated ${param} widget syntax in Databricks Runtime 15.1 and below, and migrate to the current :param parameter marker syntax in Databricks Runtime 15.2 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/legacy-widgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/legacy-widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

The `${param}` syntax for accessing widget values has been deprecated in Databricks Runtime 15.2 and above. Use the current [Databricks widgets syntax](<widgets/_index.md>), (`:param`) instead.

The legacy `${param}` syntax accesses notebook widget values on Databricks Runtime 15.1 and below. Azure Databricks recommends you [migrate to the current syntax](#syntax-migration).

## Use widget values in Databricks Runtime 15.1 and below

This section describes how to pass Databricks widgets values to `%sql` notebook cells in Databricks Runtime 15.1 and below.

1. Create widgets to specify text values.

### Python

```python
dbutils.widgets.text("database", "")
dbutils.widgets.text("table", "")
dbutils.widgets.text("filter_value", "100")
```

### Scala

```scala
 dbutils.widgets.text("database", "")
 dbutils.widgets.text("table", "")
 dbutils.widgets.text("filter_value", "100")
```

### R

```r
dbutils.widgets.text("database", "")
dbutils.widgets.text("table", "")
dbutils.widgets.text("filter_value", "100")
```

### SQL

```sql
CREATE WIDGET TEXT database DEFAULT ""
CREATE WIDGET TEXT table DEFAULT ""
CREATE WIDGET TEXT filter_value DEFAULT "100"
```

1. Pass in the widget values using the `${param}` syntax.

   ```sql
   SELECT *
   FROM ${database}.${table}
   WHERE col == ${filter_value}
   LIMIT 100
   ```

Note

To escape the `$` character in a [SQL string literal](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/string-type), use `\$`. For example, to express the string `$1,000`, use `"\$1,000"`. The `$` character cannot be escaped for [SQL identifiers](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-identifiers).

## Migrate to parameter markers

The following table shows common use cases for parameters, the original Azure Databricks widget syntax (deprecated in Databricks Runtime 15.2 and above), and the equivalent syntax using named parameter marker syntax (supported in Databricks Runtime 15.2 and above).

| Parameter use case | `${param}` original widget syntax (deprecated as of Databricks Runtime 15.2 and above) | `:param` parameter marker syntax (supported as of Databricks Runtime 15.2 and above) |
| --- | --- | --- |
| Load only data before a specified date | `WHERE date_field < '${date_param}'` You must include quotes around the date parameter and curly brackets. | `WHERE date_field < :date_param` |
| Load only data less than a specified numeric value | `WHERE price < ${max_price}` | `WHERE price < :max_price` |
| Compare two strings | `WHERE region = ${region_param}` | `WHERE region = :region_param` |
| Specify the table used in a query | `SELECT * FROM ${table_name}` | `SELECT * FROM IDENTIFIER(:table)` When a user enters this parameter, they must use the full three-level namespace to identify the table. |
| Independently specify the catalog, schema, and table used in a query | `SELECT * FROM ${catalog}.${schema}.${table}` | `SELECT * FROM IDENTIFIER(:catalog \|\| '.' \|\| :schema \|\| '.' \|\| :table)` |
| Use parameters as a template in a longer, formatted string | `"(${area_code}) ${phone_number}"` Parameter values are automatically concatenated as a string. | `format_string((%d) %d, :area_code, :phone_number)` See [Concatenate multiple parameters](<../09_Data_warehousing/query_parameters.md#concatenate-multiple-parameters>) for a complete example. |
| Create an interval | `SELECT INTERVAL ${p} MINUTE` | `SELECT CAST(:param as INTERVAL MINUTE)` |
| Filter by a list of possible values | `SELECT * from table WHERE value IN (${list_parameter})` | `SELECT * FROM samples.nyctaxi.trips WHERE array_contains(TRANSFORM(SPLIT(:list_parameter, ','), s -> TRIM(s)), dropoff_zip)` |
