---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/quick_start"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/quick-start"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Query and visualize data from a notebook

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/quick-start)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn data science basics on Azure Databricks. Using a notebook, query and visualize data stored in Unity Catalog by using SQL, Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/quick-start](https://learn.microsoft.com/en-us/azure/databricks/getting-started/quick-start); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial walks you through using an Azure Databricks notebook to query sample data stored in Unity Catalog using SQL, Python, Scala, and R and then visualize the query results in the notebook.

Tip

Tell [Genie Code](<../11_Genie/genie_code.md>) to do this for you:

```
Create a new notebook that queries @samples.nyctaxi.trips and displays a bar chart showing the average fare amount by trip distance, grouped by the pickup zip code.
```

## Requirements

To complete the tasks in this article, you must meet the following requirements:

- Your workspace must have [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) enabled. For information on getting started with Unity Catalog, see [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).
- You must have permission to use an existing compute resource or create a new compute resource. See [Compute](<../18_Compute/compute.md>) or see your Databricks administrator.

## Step 1: Create a new notebook

To create a notebook in your workspace, click ![New Icon](<../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar, and then click **Notebook**. A blank notebook opens in the workspace.

To learn more about creating and managing notebooks, see [Manage Databricks notebooks](<../20_Notebooks/notebooks_manage.md>).

## Step 2: Query a table

Query the `samples.nyctaxi.trips` table in Unity Catalog using the language of your choice. This table is one of the [sample datasets](<../06_Data_guides/databricks_datasets.md#nyctaxi>) included in the `samples` catalog.

1. Copy and paste the following code into the new empty notebook cell. This code displays the results from querying the `samples.nyctaxi.trips` table in Unity Catalog.

   ### SQL

   ```sql
   SELECT * FROM samples.nyctaxi.trips
   ```

   ### Python

   ```python
   display(spark.read.table("samples.nyctaxi.trips"))
   ```

   ### Scala

   ```scala
   display(spark.read.table("samples.nyctaxi.trips"))
   ```

   ### R

   ```r
   library(SparkR)
   display(sql("SELECT * FROM samples.nyctaxi.trips"))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

   The query results appear in the notebook.

## Step 3: Display the data

Display the average fare amount by trip distance, grouped by the pickup zip code.

1. Next to the **Table** tab, click **+** and then click **Visualization**.

   The visualization editor displays.
2. In the **Visualization Type** drop-down, verify that **Bar** is selected.
3. Select `fare_amount` for the **X column**.
4. Select `trip_distance` for the **Y column**.
5. Select `Average` as the aggregation type.
6. Select `pickup_zip` as the **Group by** column.

   ![Bar chart](<../_media/trip_distance_b5d977_dc0c55.png>)
7. Click **Save**.

## Next steps

- To learn about adding data from CSV file to Unity Catalog and visualize data, see [Tutorial: Import and visualize CSV data from a notebook](<import_visualize_data/_index.md>).
- To learn how to load data into Databricks using Apache Spark, see [Tutorial: Load and transform data using Apache Spark DataFrames](<../22_Apache_Spark/dataframes/_index.md>).
- To learn more about ingesting data into Databricks, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
- To learn more about querying data with Databricks, see [Query data](<../06_Data_guides/query/_index.md>).
- To learn more about visualizations, see [Visualizations in Databricks notebooks and SQL editor](<../06_Data_guides/visualizations.md>).
- To learn more about exploratory data analysis (EDA) techniques, see [Tutorial: EDA techniques using Databricks notebooks](<../06_Data_guides/eda_tutorial/_index.md>).
