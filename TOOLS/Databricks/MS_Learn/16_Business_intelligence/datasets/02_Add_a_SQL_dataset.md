---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/datasets/02_Add_a_SQL_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage dashboard datasets - Add a SQL dataset

[← Define datasets](<01_Define_datasets.md>) · [Manage datasets →](<03_Manage_datasets.md>) · section 2/6 of [Create and manage dashboard datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to create and manage dashboard datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can define a dataset that pulls from any available data source. In the query, identify a data source using a [fully-qualified table name](<../../06_Data_guides/query/_index.md>) in the query itself or by selecting a combination of catalog and schema from the drop-down selectors along with the table name in the query. A fully-qualified table name in the query overrides the catalog and schema selectors in the editor. If a table or column name includes spaces, wrap those identifiers in backticks in your SQL queries.

### Restrict dataset results using SQL

Dashboard viewers can access all data in a dataset, even if it's not shown in visualizations. To prevent sensitive data from being exposed in the browser, restrict the columns in the SQL query that defines the dataset. For example, instead of selecting all columns from a table, include only the specific fields required for visualizations.

Databricks recommends that you:

- Avoid `SELECT *`. Instead, explicitly select only the required columns.
- Use `WHERE` clauses or other query logic to ensure only the needed rows are included.
- Be aware of how parameters can expand dataset access when constructing queries.
- Review the schema in the **Result Table** to confirm only intended fields are available.

### Use metric views

You can use metric views in dashboards by creating a local metric view, selecting a Unity Catalog metric view as a data source, or referencing a metric view in a SQL query.

- **Create a local metric view**: When you select a table or view as a data source, the local metric view UI opens. Use the visual interface to define dimensions, measures, and joins scoped to your dashboard, without publishing to Unity Catalog. See [Local metric views](<../local_metric_views.md>).
- **Select a Unity Catalog metric view as a data source**: When you choose a metric view directly, the dataset includes all defined dimensions and measures. You cannot modify the dataset query to exclude columns or apply filters. You can add custom calculations to create additional measures or dimensions for visualization. See [What are custom calculations?](<../custom_calculations/_index.md>).
- **Reference a metric view in a query**: You can reference a metric view in a SQL query like any other view. Use this method if you want to filter or reshape the dataset. All metric view measures must be accessed using the `MEASURE` aggregate function. See [`measure` aggregate function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/measure).

To create a new metric view as you author your dashboard, see [Export as a metric view](#create-metric-views).

#### Pass parameters to a metric view

If a Unity Catalog metric view defines [parameters](<../../27_Unity_Catalog/use_parameters.md>), reference the metric view in a SQL dataset and pass each parameter as a named argument. Call the metric view as a table-valued function, and pass the argument with the `=>` operator. Wrap each measure in the `MEASURE` function, and enclose measure names that contain spaces in backticks.

The following query references a metric view that defines a `discount` parameter with `Discounted Sales` and `Total Sales` measures. It passes a fixed `discount` value of `0.20`, which overrides the default value set in the metric view:

```sql
SELECT
  MEASURE(`Discounted Sales`),
  MEASURE(`Total Sales`)
FROM catalog.schema.metric_view(discount => 0.20)
```

To use the default parameter value instead, omit the argument. For the full list of ways to query a metric view that defines parameters, including passing arguments by position and using default values, see [Query a metric view with parameters](<../../27_Unity_Catalog/use_parameters.md#query-a-metric-view-with-parameters>).

To let viewers choose the value at runtime, pass a [dashboard parameter](<../parameters/_index.md>) into the metric view argument instead of a fixed value. Reference the dashboard parameter with the `:keyword` placeholder in the metric view call. At runtime, the dashboard substitutes the viewer's selected value into the query.

The following query defines a `discount` dashboard parameter and passes it into the metric view's `discount` argument:

```sql
SELECT
  MEASURE(`Discounted Sales`),
  MEASURE(`Total Sales`)
FROM catalog.schema.metric_view(discount => :discount)
```

To expose the parameter to viewers:

1. In the **Data** tab, add the `:discount` parameter to the dataset query. See [Add a parameter to a query](<../parameters/_index.md>).
2. Add a filter widget to the dashboard canvas and connect it to the `discount` parameter. See [Show parameters on the dashboard](<../parameters/07_Static_widget_parameters.md#show-parameters-on-the-dashboard>).

When a viewer selects a value in the filter widget, the dashboard substitutes it for `:discount` and reruns the query. If you don't expose the parameter on the dashboard, the query uses the parameter's default value from the **Data** tab.
