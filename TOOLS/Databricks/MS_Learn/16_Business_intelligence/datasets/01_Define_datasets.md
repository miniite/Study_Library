---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/datasets/01_Define_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage dashboard datasets - Define datasets

[← overview](<_index.md>) · [Add a SQL dataset →](<02_Add_a_SQL_dataset.md>) · section 1/6 of [Create and manage dashboard datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to create and manage dashboard datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To define or access existing datasets, click the **Data** tab near the upper-left corner of your dashboard. For information about number of datasets each dashboard can include, see [Dashboard limits](<../limits.md>).

Note

Dashboard queries are read-only. Commands like `DESCRIBE`, `EXPLAIN`, `CREATE TABLE`, `INSERT`, or `DELETE` are not supported for defining datasets. Only queries that can be wrapped in additional SQL are valid.

To define a dataset:

1. Click the **Data** tab in the upper-left corner of your dashboard.
2. Choose one of the following options:
   - **Add data**: Use this option to either select a Unity Catalog object, create a dashboard local metric view, or upload a file:
     - Select a Unity Catalog object: Choose a table, view, or metric view as a data source. For most tables and views, datasets are defined by a default `SELECT *` query, which you can modify. When you choose a metric view as a data source, the dataset shows the result table and schema as defined in the metric view. See [Use metric views](#use-metric-views).
     - Create a local metric view: Use the visual interface to define dimensions, measures, and joins scoped to your dashboard, without publishing to Unity Catalog. See [Local metric views](<../local_metric_views.md>) and [Export as a metric view](#create-metric-views).
     - Upload file: Upload a new asset to Unity Catalog. Click **Upload file** and select the **Catalog**, **Schema**, and **Table name**. You can set a specific SQL warehouse to handle the compute associated with this upload. You can also choose to **Create a new table** or **Overwrite existing table**. You must have `MANAGE` privileges on the selected schema to overwrite an existing table.
   - **Add SQL dataset**: Use this option to write a new SQL query on any data source.
