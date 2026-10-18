---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/05_Step_3_Load_data_into_a_DataFrame"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Step 3: Load data into a DataFrame from CSV file

[← Step 2: Create a DataFrame](<04_Step_2_Create_a_DataFrame.md>) · [Step 4: View and interact with your DataFrame →](<06_Step_4_View_and_interact_with_your.md>) · section 5/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step creates a DataFrame named `df_csv` from the CSV file that you previously loaded into your Unity Catalog volume. See [spark.read.csv](https://spark.apache.org/docs/latest/sql-data-sources-csv.html).

1. Copy and paste the following code into the new empty notebook cell. This code loads baby name data into DataFrame `df_csv` from the CSV file and then displays the contents of the DataFrame.

   ### Python

   ```python
   df_csv = spark.read.csv(f"{path_volume}/{file_name}",
       header=True,
       inferSchema=True,
       sep=",")
   display(df_csv)
   ```

   ### Scala

   ```scala
   val dfCsv = spark.read
       .option("header", "true")
       .option("inferSchema", "true")
       .option("delimiter", ",")
       .csv(s"$pathVolume/$fileName")

   display(dfCsv)
   ```

   ### R

   ```r
   df_csv <- read.df(paste(path_volume, "/", file_name, sep=""),
       source="csv",
       header = TRUE,
       inferSchema = TRUE,
       delimiter = ",")

   display(df_csv)
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

You can load data from many [supported file formats](<../../06_Data_guides/formats.md>).
