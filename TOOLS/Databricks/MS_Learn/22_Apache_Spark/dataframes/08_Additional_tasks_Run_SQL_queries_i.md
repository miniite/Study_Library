---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/08_Additional_tasks_Run_SQL_queries_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Additional tasks: Run SQL queries in PySpark, Scala, and R

[← Step 5: Save the DataFrame](<07_Step_5_Save_the_DataFrame.md>) · [overview ↑](<_index.md>) · section 8/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apache Spark DataFrames provide the following options to combine SQL with PySpark, Scala, and R. You can run the following code in the same notebook that you created for this tutorial.

### Specify a column as a SQL query

Learn how to use the Apache Spark `selectExpr()` method. This is a variant of the `select()` method that accepts SQL expressions and return an updated DataFrame. This method allows you to use a SQL expression, such as `upper`.

1. Copy and paste the following code into an empty notebook cell. This code uses the Apache Spark `selectExpr()` method and the SQL `upper` expression to convert a string column to upper case (and rename the column).

   #### Python

   ```python
   display(df.selectExpr("Count", "upper(County) as big_name"))
   ```

   #### Scala

   ```scala
   display(df.selectExpr("Count", "upper(County) as big_name"))
   ```

   #### R

   ```r
   display(df_selected <- selectExpr(df, "Count", "upper(County) as big_name"))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Use `expr()` to use SQL syntax for a column

Learn how to import and use the Apache Spark `expr()` function to use SQL syntax anywhere a column would be specified.

1. Copy and paste the following code into an empty notebook cell. This code imports the `expr()` function and then uses the Apache Spark `expr()` function and the SQL `lower` expression to convert a string column to lower case (and rename the column).

   #### Python

   ```python
   from pyspark.sql.functions import expr
   display(df.select("Count", expr("lower(County) as little_name")))
   ```

   #### Scala

   ```scala
   import org.apache.spark.sql.functions.{col, expr}
   // Scala requires us to import the col() function as well as the expr() function

   display(df.select(col("Count"), expr("lower(County) as little_name")))
   ```

   #### R

   ```r
   display(df_selected <- selectExpr(df, "Count", "lower(County) as little_name"))
   # expr() function is not supported in R, selectExpr in SparkR replicates this functionality
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

### Run an arbitrary SQL query using spark.sql() function

Learn how to use the Apache Spark `spark.sql()` function to run arbitrary SQL queries.

1. Copy and paste the following code into an empty notebook cell. This code uses the Apache Spark `spark.sql()` function to query a SQL table using SQL syntax.

   #### Python

   ```python
   display(spark.sql(f"SELECT * FROM {path_table}.{table_name}"))
   ```

   #### Scala

   ```scala
   display(spark.sql(s"SELECT * FROM $pathTable.$tableName"))
   ```

   #### R

   ```r
   display(sql(paste("SELECT * FROM", path_table, ".", table_name)))
   ```
2. Press `Shift+Enter` to run the cell and then move to the next cell.

## DataFrame tutorial notebooks

The following notebooks include the examples queries from this tutorial.

### Python

#### DataFrames tutorial using Python

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/tutorial-uc-spark-dataframe-python.html)

### Scala

#### DataFrames tutorial using Scala

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/tutorial-uc-spark-dataframe-scala.html)

### R

#### DataFrames tutorial using R

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/tutorial-uc-spark-dataframe-sparkr.html)

## Additional resources

- [PySpark on Azure Databricks](<../pyspark.md>)
- [Reference for Apache Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/reference/spark)
- [Convert between PySpark and pandas DataFrames](<../pyspark_pandas_conversion.md>)
- [Pandas API on Spark](<../pandas_on_spark.md>)
