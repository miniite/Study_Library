---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/concepts_44e824/03_Data_modeling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard concepts - Data modeling

[← Common use cases](<02_Common_use_cases.md>) · [Visualizations →](<04_Visualizations.md>) · section 3/7 of [Dashboard concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about AI/BI dashboards, a data visualization platform for building interactive reports and sharing insights across your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts](https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Datasets

Datasets define the data sources that power your dashboard visualizations. Each dataset is based on a table, view, metric view, or custom SQL query.

| Dataset type | Description |
| --- | --- |
| [Table or view](<../datasets/01_Define_datasets.md#define-datasets>) | Connect directly to Unity Catalog tables or views. The dataset inherits the schema from the source object. |
| [Metric view](<../datasets/02_Add_a_SQL_dataset.md#use-metric-views>) | Use metric views to pre-define dimensions, measures, and aggregations. Metric views provide consistent metrics across multiple dashboards. |
| [Custom SQL query](<../datasets/_index.md>) | Write custom SQL queries to join tables, filter data, or transform columns before visualization. |

Datasets support the following features:

- **Custom calculations**: Define calculated measures and dimensions specific to the dataset
- **Prompt matching**: Enable natural language prompts when using Genie Code
- **Caching**: Improve performance with automatic caching for datasets under 100MB and under 100,000 rows
- **Bundled sharing**: Datasets are included when you share, export, or import dashboards

For details, see [Create and manage dashboard datasets](<../datasets/_index.md>).

### Custom calculations

Custom calculations let you create new metrics and transformations without modifying your source data. You can define up to 200 custom calculations per dataset.

| Calculation type | Description |
| --- | --- |
| [Calculated measures](<../custom_calculations/_index.md>) | Aggregated values such as total revenue, average cost, or profit margin. Calculated measures automatically adjust to the dimensions in your visualization. |
| [Calculated dimensions](<../custom_calculations/_index.md>) | Unaggregated values or transformations such as categorizing age ranges, concatenating fields, or formatting dates. |
| [Level of detail expressions](<../level_of_detail/_index.md>) | Control aggregation granularity independently of your visualization groupings. Use fixed LOD for dataset-wide aggregates or exclude LOD for coarser-grained calculations. |
| [Window functions](<../custom_calculations/_index.md>) | Perform calculations across a set of rows, such as rolling averages, cumulative sums, or trailing N-day metrics. |

Custom calculations support SQL expressions including aggregate functions, window functions, and conditional logic. You can reference other calculations to build complex metrics incrementally.

For details, see [What are custom calculations?](<../custom_calculations/_index.md>) and [Level of detail (LOD) expressions](<../level_of_detail/_index.md>). To define time-series and period-over-period metrics in the semantic layer instead of per-dashboard, see [Window measures](<../../27_Unity_Catalog/advanced_techniques/01_Window_measures.md#window-measures>).
