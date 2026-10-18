---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/01_Python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Python

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Define variables and copy public data into a Unity Catalog volume](#define-variables)
- [Create a DataFrame with Python](#create-dataframe)
- [Load data into a DataFrame from CSV file](#create-dataframe-from-csv)
- [View and interact with a DataFrame](#interact-with-dataframe)
- [Save the DataFrame](#save-dataframe)
- [Run SQL queries in PySpark](#run-sql)

See also [Apache Spark PySpark API reference](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe).

## Scala

- [Define variables and copy public data into a Unity Catalog volume](#define-variables)
- [Create a DataFrame with Scala](#create-dataframe)
- [Load data into a DataFrame from CSV file](#create-dataframe-from-csv)
- [View and interacting with a DataFrame](#interact-with-dataframe)
- [Save the DataFrame](#save-dataframe)
- [Run SQL queries in Apache Spark](#run-sql)

See also [Apache Spark Scala API reference](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/index.html).

## R

- [Define variables and copy public data into a Unity Catalog volume](#define-variables)
- [Create a SparkR SparkDataFrames](#create-dataframe)
- [Load data into a DataFrame from CSV file](#create-dataframe-from-csv)
- [View and interact with a DataFrame](#interact-with-dataframe)
- [Save the DataFrame](#save-dataframe)
- [Run SQL queries in SparkR](#run-sql)

See also [Apache SparkR API reference](https://spark.apache.org/docs/latest/sparkr.html#sparkdataframe).

## What is a DataFrame?

A DataFrame is a two-dimensional labeled data structure with columns of potentially different types. You can think of a DataFrame like a spreadsheet, a SQL table, or a dictionary of series objects. Apache Spark DataFrames provide a rich set of functions (select columns, filter, join, aggregate) that allow you to solve common data analysis problems efficiently.

Apache Spark DataFrames are an abstraction built on top of Resilient Distributed Datasets (RDDs). Spark DataFrames and Spark SQL use a unified planning and optimization engine, allowing you to get nearly identical performance across all supported languages on Azure Databricks (Python, SQL, Scala, and R).
