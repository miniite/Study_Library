---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/06_Step_4_View_and_interact_with_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Step 4: View and interact with your DataFrame

[← Step 3: Load data into a DataFrame from CSV file](<05_Step_3_Load_data_into_a_DataFrame.md>) · [Step 5: Save the DataFrame →](<07_Step_5_Save_the_DataFrame.md>) · section 6/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

View and interact with your baby names DataFrames using the following methods.

### Print the DataFrame schema

Learn how to display the schema of an Apache Spark DataFrame. Apache Spark uses the term *schema* to refer to the names and data types of the columns in the DataFrame.

Note

Azure Databricks also uses the term schema to describe a collection of tables registered to a catalog.

1. Copy and paste the following code into an empty notebook cell. This code shows the schema of your DataFrames with the `.printSchema()` method to view the schemas of the two DataFrames - to prepare to union the two DataFrames.

   #### Python

   ```python
   df_csv.printSchema()
   df1.printSchema()
   ```

   #### Scala

   ```scala
   dfCsv.printSchema()
   df1.printSchema()
   ```

   #### R

   ```r
   printSchema(df_csv)
   printSchema(df1)
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Rename column in the DataFrame

Learn how to rename a column in a DataFrame.

1. Copy and paste the following code into an empty notebook cell. This code renames a column in the `df1_csv` DataFrame to match the respective column in the `df1` DataFrame. This code uses the Apache Spark `withColumnRenamed()` method.

   #### Python

   ```python
   df_csv = df_csv.withColumnRenamed("First Name", "First_Name")
   df_csv.printSchema()
   ```

   #### Scala

   ```scala
   val dfCsvRenamed = dfCsv.withColumnRenamed("First Name", "First_Name")
   // when modifying a DataFrame in Scala, you must assign it to a new variable
   dfCsvRenamed.printSchema()
   ```

   #### R

   ```r
   df_csv <- withColumnRenamed(df_csv, "First Name", "First_Name")
   printSchema(df_csv)
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Combine DataFrames

Learn how to create a new DataFrame that adds the rows of one DataFrame to another.

1. Copy and paste the following code into an empty notebook cell. This code uses the Apache Spark `union()` method to combine the contents of your first DataFrame `df` with DataFrame `df_csv` containing the baby names data loaded from the CSV file.

   #### Python

   ```python
   df = df1.union(df_csv)
   display(df)
   ```

   #### Scala

   ```scala
   val df = df1.union(dfCsvRenamed)
   display(df)
   ```

   #### R

   ```r
   display(df <- union(df1, df_csv))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Filter rows in a DataFrame

Discover the most popular baby names in your data set by filtering rows, using the Apache Spark `.filter()` or `.where()` methods. Use filtering to select a subset of rows to return or modify in a DataFrame. There is no difference in performance or syntax, as seen in the following examples.

#### Using .filter() method

1. Copy and paste the following code into an empty notebook cell. This code uses the Apache Spark `.filter()` method to display those rows in the DataFrame with a count of more than 50.

   ##### Python

   ```python
   display(df.filter(df["Count"] > 50))
   ```

   ##### Scala

   ```scala
   display(df.filter(df("Count") > 50))
   ```

   ##### R

   ```r
   display(filteredDF <- filter(df, df$Count > 50))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

#### Using .where() method

1. Copy and paste the following code into an empty notebook cell. This code uses the Apache Spark `.where()` method to display those rows in the DataFrame with a count of more than 50.

   ##### Python

   ```python
   display(df.where(df["Count"] > 50))
   ```

   ##### Scala

   ```scala
   display(df.where(df("Count") > 50))
   ```

   ##### R

   ```r
   display(filtered_df <- where(df, df$Count > 50))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Select columns from a DataFrame and order by frequency

Learn about which baby name frequency with the `select()` method to specify the columns from the DataFrame to return. Use the Apache Spark `orderby` and `desc` functions to order the results.

The pyspark.sql module for Apache Spark provides support for SQL functions. Among these functions that we use in this tutorial are the Apache Spark `orderBy()`, `desc()`, and `expr()` functions. You enable the use of these functions by importing them into your session as needed.

1. Copy and paste the following code into an empty notebook cell. This code imports the `desc()` function and then uses the Apache Spark `select()` method and Apache Spark `orderBy()` and `desc()` functions to display the most common names and their counts in descending order.

   #### Python

   ```python
   from pyspark.sql.functions import desc
   display(df.select("First_Name", "Count").orderBy(desc("Count")))
   ```

   #### Scala

   ```scala
   import org.apache.spark.sql.functions.desc
   display(df.select("First_Name", "Count").orderBy(desc("Count")))
   ```

   #### R

   ```r
   display(arrange(select(df, df$First_Name, df$Count), desc(df$Count)))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Create a subset DataFrame

Learn how to create a subset DataFrame from an existing DataFrame.

1. Copy and paste the following code into an empty notebook cell. This code uses the Apache Spark `filter` method to create a new DataFrame restricting the data by year, count, and sex. It uses the Apache Spark `select()` method to limit the columns. It also uses the Apache Spark `orderBy()` and `desc()` functions to sort the new DataFrame by count.

   #### Python

   ```python
   subsetDF = df.filter((df["Year"] == 2009) & (df["Count"] > 100) & (df["Sex"] == "F")).select("First_Name", "County", "Count").orderBy(desc("Count"))
   display(subsetDF)
   ```

   #### Scala

   ```scala
   val subsetDF = df.filter((df("Year") === 2009) && (df("Count") > 100) && (df("Sex") === "F")).select("First_Name", "County", "Count").orderBy(desc("Count"))

   display(subsetDF)
   ```

   #### R

   ```r
   subsetDF <- select(filter(df, (df$Count > 100) & (df$year == 2009) & df["Sex"] == "F")), "First_Name", "County", "Count")
   display(subsetDF)
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.
