---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/datasets/03_Manage_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage dashboard datasets - Manage datasets

[← Add a SQL dataset](<02_Add_a_SQL_dataset.md>) · [View the results table →](<04_View_the_results_table.md>) · section 3/6 of [Create and manage dashboard datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to create and manage dashboard datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After defining a dataset, use the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the dataset name to access the following options:

- **Rename**: Give your dataset a descriptive name so you and your team can quickly identify the queries you want to edit or review.
- **Suggest name**: Automatically generate a suggested name based on the query. You can edit this name after it's generated.
- **Clone**: Create an in-place copy of your query. You can edit the query after it is cloned.
- **Delete**: Delete a dataset. This option is unavailable if the dataset is being used on the canvas.
- **Download**: You can download the dataset as a CSV, TSV, or Excel file.

  ![Menu shows the dataset options](<../../_media/lakeview_dataset_options_376535_835897.png>)

Note

Datasets currently in use on the canvas appear in bold text with a blue icon, while unused datasets have a grey icon and non-bolded names.
