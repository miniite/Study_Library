---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/03_Step_1_Define_variables_and_load_C"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Step 1: Define variables and load CSV file

[← Requirements](<02_Requirements.md>) · [Step 2: Create a DataFrame →](<04_Step_2_Create_a_DataFrame.md>) · section 3/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step defines variables for use in this tutorial and then loads a CSV file containing baby name data from [health.data.ny.gov](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) into your Unity Catalog volume. You need the names of a Unity Catalog catalog, schema, and volume.

Tip

If you don't know your catalog and schema names, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar. The workspace catalog shares a name with your workspace and is listed in the catalog panel. Expand it to see available schemas. Free Edition and free trial users can use the workspace catalog and the `default` schema.

If you don't have a volume, create one by running the following command in a notebook cell (replace `<catalog_name>` and `<schema_name>` with your values):

```sql
CREATE VOLUME IF NOT EXISTS <catalog_name>.<schema_name>.my_volume
```

1. Open a new notebook by clicking the ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) icon. To learn how to navigate Azure Databricks notebooks, see [Customize Azure Databricks notebook appearance](<../../20_Notebooks/notebook_ui.md>).
2. Copy and paste the following code into the new empty notebook cell. Replace `<catalog-name>`, `<schema-name>`, and `<volume-name>` with the catalog, schema, and volume names for a Unity Catalog volume. Replace `<table_name>` with a table name of your choice. You load baby name data into this table later in this tutorial.

   ### Python

   ```python
   catalog = "<catalog_name>"
   schema = "<schema_name>"
   volume = "<volume_name>"
   download_url = "https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv"
   file_name = "rows.csv"
   table_name = "<table_name>"
   path_volume = "/Volumes/" + catalog + "/" + schema + "/" + volume
   path_table = catalog + "." + schema
   print(path_table) # Show the complete path
   print(path_volume) # Show the complete path
   ```

   ### Scala

   ```scala
   val catalog = "<catalog_name>"
   val schema = "<schema_name>"
   val volume = "<volume_name>"
   val downloadUrl = "https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv"
   val fileName = "rows.csv"
   val tableName = "<table_name>"
   val pathVolume = s"/Volumes/$catalog/$schema/$volume"
   val pathTable = s"$catalog.$schema"
   print(pathVolume) // Show the complete path
   print(pathTable) // Show the complete path
   ```

   ### R

   ```r
   catalog <- "<catalog_name>"
   schema <- "<schema_name>"
   volume <- "<volume_name>"
   download_url <- "https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv"
   file_name <- "rows.csv"
   table_name <- "<table_name>"
   path_volume <- paste("/Volumes/", catalog, "/", schema, "/", volume, sep = "")
   path_table <- paste(catalog, ".", schema, sep = "")
   print(path_volume) # Show the complete path
   print(path_table) # Show the complete path
   ```
3. Press `Shift+Enter` to run the cell and create a new blank cell.
4. Load the CSV file into your volume. Choose one of the following methods:

   - **Upload using the workspace UI** — Use this method if you are on [Databricks Free Edition](<../../03_Sign_up_for_Databricks/free_edition_limitations.md>), or if the code download in option B fails with a network error. Free Edition and other serverless compute environments restrict outbound internet access, so you must upload the file from your local machine.
   - **Download using code** — Use this method if your compute environment has outbound internet access.

   **Option A: Upload using the workspace UI**

   1. On your local machine, open [health.data.ny.gov/api/views/jxy9-yhdk/rows.csv](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) in your browser. The file downloads to your computer as `rows.csv`, which matches the `file_name` variable defined previously.
   2. Go back to your Azure Databricks workspace. In the sidebar, click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New > Add or upload data**.
   3. Click **Upload files to a volume**.
   4. Click **browse** and select the `rows.csv` file, or drag and drop it into the upload area.
   5. Under **Destination volume**, select the volume you specified above.
   6. After the upload finishes, return to your notebook and continue with [Step 2](#create-dataframe).

   For more details about uploading files, see [Work with files in Unity Catalog volumes](<../../06_Data_guides/volume_files/_index.md>).

   **Option B: Download using code**

   Copy and paste the following code into the new empty notebook cell. This code copies the `rows.csv` file from [health.data.ny.gov](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) into your Unity Catalog volume using the [Databricks dbutils](<../../23_Developers/databricks_utils/04_File_system_utility_dbutils_fs.md#cp-command-dbutilsfscp>) command. Press `Shift+Enter` to run the cell and then move to the next cell.

   ### Python

   ```python
   dbutils.fs.cp(f"{download_url}", f"{path_volume}/{file_name}")
   ```

   ### Scala

   ```scala
   dbutils.fs.cp(downloadUrl, s"$pathVolume/$fileName")
   ```

   ### R

   ```r
   dbutils.fs.cp(download_url, paste(path_volume, "/", file_name, sep = ""))
   ```
