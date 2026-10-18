---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/import_visualize_data/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Import and visualize CSV data from a notebook - Requirements

[← overview](<_index.md>) · [Step 2: Define variables →](<02_Step_2_Define_variables.md>) · section 1/6 of [Tutorial: Import and visualize CSV data from a notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn to use a Databricks notebook to import a CSV file into Unity Catalog, load data into a DataFrame, and visualize data by using Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete the tasks in this article, you must meet the following requirements:

- Your workspace must have [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled. For information on getting started with Unity Catalog, see [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>). Azure Databricks Free Edition and free trial workspaces have Unity Catalog enabled by default.
- You must have the `WRITE VOLUME` privilege on a volume, the `USE SCHEMA` privilege on the parent schema, and the `USE CATALOG` privilege on the parent catalog. Free Edition users have these privileges on the workspace catalog and `default` schema by default.
- You must have permission to use an existing compute resource or create a new compute resource. See [Compute](<../../18_Compute/compute.md>) or see your Azure Databricks administrator.

Tip

For a completed notebook for this article, see [Import and visualize data notebooks](#notebook).

## Step 1: Create a new notebook

To create a notebook in your workspace, click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar, and then click **Notebook**. A blank notebook opens in the workspace.

To learn more about creating and managing notebooks, see [Manage Databricks notebooks](<../../20_Notebooks/notebooks_manage.md>).
