---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/datasets/04_View_the_results_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage dashboard datasets - View the results table

[← Manage datasets](<03_Manage_datasets.md>) · [Generate views from datasets →](<05_Generate_views_from_datasets.md>) · section 4/6 of [Create and manage dashboard datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to create and manage dashboard datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a dataset, the query runs automatically, and the results appear as a table in the pane below the editor. Each column includes an icon indicating its data type.

The results table header includes data-exploration controls. You can pin and format columns, search the results, open a column explorer, filter the results using natural language, and open the selection details panel to expand a single cell, view range statistics, and profile a column. The same controls are available in the metric view preview grid.

To sort column values:

- Hover over each column to show the ![Sort icon](<../../_media/sort_icon_09e547_ed510b.png>) sort icon.
- Click the icon to sort the values in ascending or descending order.

### View the query result schema

To view the schema of your defined dataset, click **Schema** to the right of **Result Table**. The **Schema** tab lists all fields from the defined dataset. Each field is labeled with an icon denoting the column's datatype. If the underlying tables or views include comments, they appear in the **Schema** tab.
