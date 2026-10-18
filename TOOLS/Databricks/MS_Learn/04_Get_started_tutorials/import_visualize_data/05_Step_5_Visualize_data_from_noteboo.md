---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/import_visualize_data/05_Step_5_Visualize_data_from_noteboo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Import and visualize CSV data from a notebook - Step 5: Visualize data from notebook

[← Step 4: Load CSV data into a DataFrame](<04_Step_4_Load_CSV_data_into_a_DataFr.md>) · [Step 6: Save the DataFrame to a table →](<06_Step_6_Save_the_DataFrame_to_a_tab.md>) · section 5/6 of [Tutorial: Import and visualize CSV data from a notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn to use a Databricks notebook to import a CSV file into Unity Catalog, load data into a DataFrame, and visualize data by using Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you use the `display()` method to display the contents of the DataFrame in a table in the notebook, and then visualize the data in a word cloud chart in the notebook.

1. Copy and paste the following code into the new empty notebook cell, and then click **Run cell** to display the data in a table.

   ### Python

   ```python
   display(df)
   ```

   ### Scala

   ```scala
   display(df)
   ```

   ### R

   ```r
   display(df)
   ```
2. Review the results in the table.
3. Next to the **Table** tab, click **+** and then click **Visualization**.
4. In the visualization editor, click **Visualization Type**, and verify that **Word cloud** is selected.
5. In the **Words column**, verify that `First Name` is selected.
6. In **Frequencies limit**, click `35`.

   ![word cloud chart](<../../_media/word_cloud_0bc4f1_f8fde5.png>)
7. Click **Save**.
