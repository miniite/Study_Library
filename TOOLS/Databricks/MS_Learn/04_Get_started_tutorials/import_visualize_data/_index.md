---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/import_visualize_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Import and visualize CSV data from a notebook

**Learn page, split into 6 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use a Databricks notebook to import a CSV file into Unity Catalog, load data into a DataFrame, and visualize data by using Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial walks you through using a Azure Databricks notebook to import data from a CSV file containing baby name data from [health.data.ny.gov](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) into your Unity Catalog volume using Python, Scala, and R. You also learn to modify a column name, visualize the data, and save to a table.

Note

If you are using [Databricks Free Edition](<../../03_Sign_up_for_Databricks/free_edition_limitations.md>), select the **Python** tab for all code examples in this tutorial. Free Edition does not support R or Scala. Additionally, Free Edition restricts outbound internet access, so you must upload the CSV file using the workspace UI instead of downloading it with code. See [Step 3](#import-csv) for detailed instructions.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Define variables](<02_Step_2_Define_variables.md>)
3. [Step 3: Import CSV file](<03_Step_3_Import_CSV_file.md>)
4. [Step 4: Load CSV data into a DataFrame](<04_Step_4_Load_CSV_data_into_a_DataFr.md>)
5. [Step 5: Visualize data from notebook](<05_Step_5_Visualize_data_from_noteboo.md>)
6. [Step 6: Save the DataFrame to a table](<06_Step_6_Save_the_DataFrame_to_a_tab.md>)
