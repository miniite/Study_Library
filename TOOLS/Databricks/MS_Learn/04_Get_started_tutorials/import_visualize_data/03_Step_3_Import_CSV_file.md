---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/import_visualize_data/03_Step_3_Import_CSV_file"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Import and visualize CSV data from a notebook - Step 3: Import CSV file

[← Step 2: Define variables](<02_Step_2_Define_variables.md>) · [Step 4: Load CSV data into a DataFrame →](<04_Step_4_Load_CSV_data_into_a_DataFr.md>) · section 3/6 of [Tutorial: Import and visualize CSV data from a notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn to use a Databricks notebook to import a CSV file into Unity Catalog, load data into a DataFrame, and visualize data by using Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you import a CSV file containing baby name data from [health.data.ny.gov](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) into your Unity Catalog volume. Choose one of the following methods:

- **Upload using the workspace UI** — Use this method if you are on [Databricks Free Edition](<../../03_Sign_up_for_Databricks/free_edition_limitations.md>), or if the code download in option B fails with a network error. Free Edition and other serverless compute environments restrict outbound internet access, so you must upload the file from your local machine.
- **Download using code** — Use this method if your compute environment has outbound internet access.

### Option A: Upload using the workspace UI

1. On your local machine, open [health.data.ny.gov/api/views/jxy9-yhdk/rows.csv](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) in your browser. The file downloads to your computer as `rows.csv`.
2. Find the downloaded file on your computer and rename it from `rows.csv` to `baby_names.csv`. This matches the `file_name` variable you defined in Step 2.
3. Go back to your Azure Databricks workspace. In the sidebar, click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New > Add or upload data**.
4. Click **Upload files to a volume**.
5. Click **browse** and select the `baby_names.csv` file, or drag and drop it into the upload area.
6. Under **Destination volume**, select the volume you specified in Step 2.
7. After the upload finishes, return to your notebook and continue with [Step 4](#create-dataframe-from-csv).

For more details about uploading files, see [Work with files in Unity Catalog volumes](<../../06_Data_guides/volume_files/_index.md>).

### Option B: Download using code

1. Copy and paste the following code into the new empty notebook cell. This code copies the `rows.csv` file from [health.data.ny.gov](https://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv) into your Unity Catalog volume using the [Databricks dbutils](<../../23_Developers/databricks_utils/04_File_system_utility_dbutils_fs.md#cp-command-dbutilsfscp>) command.
2. Press `Shift+Enter` to run the cell and then move to the next cell.

   #### Python

   ```python
   dbutils.fs.cp(f"{download_url}", f"{path_volume}" + "/" + f"{file_name}")
   ```

   #### Scala

   ```scala
   dbutils.fs.cp(downloadUrl, s"${pathVolume}/${fileName}")
   ```

   #### R

   ```r
   dbutils.fs.cp(download_url, paste(path_volume, "/", file_name, sep = ""))
   ```
