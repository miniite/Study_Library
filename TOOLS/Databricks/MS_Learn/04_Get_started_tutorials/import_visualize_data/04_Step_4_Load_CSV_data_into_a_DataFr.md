---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/import_visualize_data/04_Step_4_Load_CSV_data_into_a_DataFr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Import and visualize CSV data from a notebook - Step 4: Load CSV data into a DataFrame

[← Step 3: Import CSV file](<03_Step_3_Import_CSV_file.md>) · [Step 5: Visualize data from notebook →](<05_Step_5_Visualize_data_from_noteboo.md>) · section 4/6 of [Tutorial: Import and visualize CSV data from a notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn to use a Databricks notebook to import a CSV file into Unity Catalog, load data into a DataFrame, and visualize data by using Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a DataFrame named `df` from the CSV file that you previously loaded into your Unity Catalog volume by using the [spark.read.csv](https://spark.apache.org/docs/latest/sql-data-sources-csv.html) method.

1. Copy and paste the following code into the new empty notebook cell. This code loads baby name data into DataFrame `df` from the CSV file.
2. Press `Shift+Enter` to run the cell and then move to the next cell.

   ### Python

   ```python
   df = spark.read.csv(f"{path_volume}/{file_name}",
     header=True,
     inferSchema=True,
     sep=",")
   ```

   ### Scala

   ```scala
   val df = spark.read
       .option("header", "true")
       .option("inferSchema", "true")
       .option("delimiter", ",")
       .csv(s"${pathVolume}/${fileName}")
   ```

   ### R

   ```r
   # Load the SparkR package that is already preinstalled on the cluster.
   library(SparkR)

   df <- read.df(paste(path_volume, "/", file_name, sep=""),
     source="csv",
     header = TRUE,
     inferSchema = TRUE,
     delimiter = ",")
   ```

You can load data from many [supported file formats](<../../06_Data_guides/formats.md>).
