---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames

**Learn page, split into 8 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.

Note

If you are using [Databricks Free Edition](<../../03_Sign_up_for_Databricks/free_edition_limitations.md>), select the **Python** tab for all code examples in this tutorial. Free Edition does not support R or Scala. Additionally, Free Edition restricts outbound internet access, so you must upload the CSV file using the workspace UI instead of downloading it with code. See [Step 1](#define-variables) for detailed instructions.

By the end of this tutorial, you will understand what a [DataFrame](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe) is and be familiar with the following tasks:

## Sections (read in order)

1. [Python](<01_Python.md>)
2. [Requirements](<02_Requirements.md>)
3. [Step 1: Define variables and load CSV file](<03_Step_1_Define_variables_and_load_C.md>)
4. [Step 2: Create a DataFrame](<04_Step_2_Create_a_DataFrame.md>)
5. [Step 3: Load data into a DataFrame from CSV file](<05_Step_3_Load_data_into_a_DataFrame.md>)
6. [Step 4: View and interact with your DataFrame](<06_Step_4_View_and_interact_with_your.md>)
7. [Step 5: Save the DataFrame](<07_Step_5_Save_the_DataFrame.md>)
8. [Additional tasks: Run SQL queries in PySpark, Scala, and R](<08_Additional_tasks_Run_SQL_queries_i.md>)
