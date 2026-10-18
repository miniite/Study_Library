---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/06_Query_based_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Query-based parameters

[← Apply date range parameters](<05_Apply_date_range_parameters.md>) · [Static widget parameters →](<07_Static_widget_parameters.md>) · section 6/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query-based parameters allow authors to define a dynamic or static list of values that viewers can choose from when setting parameters as they explore data in a dashboard. They are defined by combining a field filter and a parameter filter in a single filter widget.

To create a query-based parameter, the dashboard author performs the following steps:

1. Create a dataset whose result set is limited to a list of possible parameter values.
2. Create a dataset query that uses a parameter.
3. Configure a filter widget on the canvas that filters on a field and uses a parameter.
   - The **Fields** configurations should be set to use the field with the desired list of eligible parameter values.
   - The **Parameters** configuration should be set to select a parameter value.

See [Use query-based parameters](<../query_based_params.md>) for a step-by-step tutorial that demonstrates how to add a query-based parameter and visualization.

Note

If a dataset used in query-based parameters is also used in other visualizations on a dashboard, a viewer's filter selection modifies all connected queries. To avoid this, authors should create a dedicated dataset for query-based parameters that is not used in any other visualizations on the dashboard.

### Create a dynamic parameter list

To create a dynamic dataset that populates the drop-down that viewers use to select parameter values, write a SQL query that returns a single field and includes all the values in that field. Any new value in that field is automatically added as a parameter selection. An example SQL query is as follows:

```sql
 SELECT
    DISTINCT c_mktsegment
  FROM
    samples.tpch.customer
```



### Create a static parameter list

You can create a static dataset that only includes values you hardcode into your dataset. An example query is as follows:

```sql
SELECT
  *
FROM
  (
    VALUES
      ('MACHINERY'),
      ('BUILDING'),
      ('FURNITURE'),
      ('HOUSEHOLD'),
      ('AUTOMOBILE')
  ) AS data(available_choices)
```

## Remove a query parameter

To remove a parameter, delete it from your query.
