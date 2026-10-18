---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/03_Should_I_filter_on_a_field_or_a_pa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Should I filter on a field or a parameter?

[← Filter widgets](<02_Filter_widgets.md>) · [Filters in published dashboard URLs →](<04_Filters_in_published_dashboard_URL.md>) · section 3/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For relatively small datasets, field filters often perform more efficiently than parameters because Azure Databricks applies them in the browser without rerunning the query.

Parameters substitute values at runtime and always require the associated query to rerun. However, parameters can offer greater flexibility for query optimization. Field filters wrap your SQL in a common table expression (CTE) and apply at the end of a query, which can be less efficient in some cases.

With parameters, you can place filter conditions anywhere in the query, such as before a join rather than after it. This flexibility lets you optimize query performance based on your data structure and access patterns. For example, filtering before a join significantly reduces the data processed during the join operation.

The following table compares filtering directly on dataset fields with filtering using parameters.

| **Filtering type** | **Description** | **Performance** | **Versatility** |
| --- | --- | --- | --- |
| **Filtering on a field** | Applied directly to dataset fields without modifying the dataset. | Typically faster. Small datasets can be filtered in the browser. Large datasets are filtered by re-running the query with the filter predicate applied. See [Dataset optimization and caching](<../caching.md>). | Limited to filtering resolved dataset results. Cannot be used in subqueries or in custom conditional logic. |
| **Filtering on a parameter** | Substitutes values directly into the dataset query at runtime. | Requires re-running the query whenever the parameter value changes. | Can be used in subqueries, conditional logic, or to modify query structure. |

### Filter types

Field and parameter filters support various filter types:

- **Field filters:** Single value, multiple values, date picker, date range picker, text entry, range slider. See [Filter on fields](<../field_filters.md>).
- **Parameter filters:** Single value, multiple values, date picker, date range. See [Work with dashboard parameters](<../parameters/_index.md>).

For examples that show how to configure different filter types, see [Dashboard filter types](<../filter_types.md>).
