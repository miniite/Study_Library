---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/07_Step_5_Save_the_DataFrame"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Step 5: Save the DataFrame

[← Step 4: View and interact with your DataFrame](<06_Step_4_View_and_interact_with_your.md>) · [Additional tasks: Run SQL queries in PySpark, Scala, and R →](<08_Additional_tasks_Run_SQL_queries_i.md>) · section 7/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Learn how to save a DataFrame,. You can either save your DataFrame to a table or write the DataFrame to a file or multiple files.

### Save the DataFrame to a table

Azure Databricks uses the Delta Lake format for all tables by default. To save your DataFrame, you must have `CREATE` table privileges on the catalog and schema.

1. Copy and paste the following code into an empty notebook cell. This code saves the contents of the DataFrame to a table using the variable you defined at the start of this tutorial.

   #### Python

   ```python
   df.write.mode("overwrite").saveAsTable(f"{path_table}.{table_name}")
   ```

   #### Scala

   ```scala
   df.write.mode("overwrite").saveAsTable(s"$pathTable" + "." + s"$tableName")
   ```

   #### R

   ```r
   saveAsTable(df, paste(path_table, ".", table_name), mode = "overwrite")
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

Most Apache Spark applications work on large data sets and in a distributed fashion. Apache Spark writes out a directory of files rather than a single file. Delta Lake splits the Parquet folders and files. Many data systems can read these directories of files. Azure Databricks recommends using tables over file paths for most applications.

### Save the DataFrame to JSON files

1. Copy and paste the following code into an empty notebook cell. This code saves the DataFrame to a directory of JSON files.

   #### Python

   ```python
   df.write.format("json").mode("overwrite").save("/tmp/json_data")
   ```

   #### Scala

   ```scala
   df.write.format("json").mode("overwrite").save("/tmp/json_data")
   ```

   #### R

   ```r
   write.df(df, path = "/tmp/json_data", source = "json", mode = "overwrite")
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Read the DataFrame from a JSON file

Learn how to use the Apache Spark `spark.read.format()` method to read JSON data from a directory into a DataFrame.

1. Copy and paste the following code into an empty notebook cell. This code displays the JSON files you saved in the previous example.

   #### Python

   ```python
   display(spark.read.format("json").json("/tmp/json_data"))
   ```

   #### Scala

   ```scala
   display(spark.read.format("json").json("/tmp/json_data"))
   ```

   #### R

   ```r
   display(read.json("/tmp/json_data"))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.
