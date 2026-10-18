---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and manage Delta Lake tables - Prerequisites

[← overview](<_index.md>) · [Create a table →](<02_Create_a_table.md>) · section 1/9 of [Tutorial: Create and manage Delta Lake tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Create, upsert, read, write, update, delete, display history, query using time travel, optimize, liquid clustering, and clean up operations for Delta Lake tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial](https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you need:

- Permission to use an existing compute resource or create a new compute resource. See [Compute](<../../18_Compute/compute.md>).
- Unity Catalog permissions: `USE CATALOG`, `USE SCHEMA`, and `CREATE TABLE` on the `workspace` catalog. To set these permissions, see your Databricks administrator or [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

These examples rely on a dataset called *Synthetic Person Records: 10K to 10M Records*. This dataset contains fictitious records of people, including their first and last names, gender, and age.

First, download the dataset for this tutorial.

1. Visit the [Synthetic Person Records: 10K to 10M Records](https://www.kaggle.com/datasets/swainproject/synthetic-data-person/) page on Kaggle.
2. Click **Download** and then **Download dataset as zip**. This downloads a file named `archive.zip` to your local machine.
3. Extract the `archive` folder from the `archive.zip` file.

Next, upload the `person_10000.csv` dataset to a Unity Catalog [volume](<../../06_Data_guides/volumes/_index.md>) within your Azure Databricks workspace. Azure Databricks recommends uploading your data to a Unity Catalog volume because volumes provide capabilities for accessing, storing, governing, and organizing files.

1. Open Catalog Explorer by clicking ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. In Catalog Explorer, click ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add data** and **Create a volume**.
3. Name the volume `my-volume` and select **Managed volume** as the volume type.
4. Select the `workspace` catalog and the `default` schema, and then click **Create**.
5. Open `my-volume` and click **Upload to this volume**.
6. Drag and drop or browse to and select the `person_10000.csv` file from within the `archive` folder on your local machine.
7. Click **Upload**.

Last, create a notebook for running the sample code.

1. Click ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **New** in the sidebar.
2. Click ![Notebook icon.](<../../_media/notebookicon_17a6eb_3395a3.svg>) **Notebook** to create a new notebook.
3. Choose a language for the notebook.
