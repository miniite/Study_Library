---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with DataFrames and tables in R

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use R, SparkR, sparklyr, and dplyr to work with R data.frames, Spark DataFrames, and tables in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables](https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

SparkR in Databricks is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver#platform-feature-lifecycle) in Databricks Runtime 16.0 and above. Databricks recommends using [sparklyr](<../sparklyr.md>) instead.

This article describes how to use R packages such as [SparkR](<../overview.md>), [sparklyr](<../sparklyr.md>), and [dplyr](https://dplyr.tidyverse.org/) to work with R `data.frame`s, [Spark DataFrames](https://spark.apache.org/docs/latest/sparkr.html#sparkdataframe), and in-memory tables.

Note that as you work with SparkR, sparklyr, and dplyr, you may find that you can complete a particular operation with all of these packages, and you can use the package that you are most comfortable with. For example, to run a query, you can call functions such as `SparkR::sql`, `sparklyr::sdf_sql`, and `dplyr::select`. At other times, you might be able to complete an operation with just one or two of these packages, and the operation you choose depends on your usage scenario. For example, the way you call `sparklyr::sdf_quantile` differs slightly from the way you call `dplyr::percentile_approx`, even though both functions calcuate quantiles.

You can use SQL as a bridge between SparkR and sparklyr. For example, you can use `SparkR::sql` to query tables that you create with sparklyr. You can use `sparklyr::sdf_sql` to query tables that you create with SparkR. And `dplyr` code always gets translated to SQL in memory before it is run. See also [API interoperability](<../sparkr_vs_sparklyr.md#api-interoperability>) and [SQL Translation](https://spark.rstudio.com/guides/dplyr.html#sql-translation).

## Sections (read in order)

1. [Load SparkR, sparklyr, and dplyr](<01_Load_SparkR_sparklyr_and_dplyr.md>)
2. [Upload a JSON data file to your workspace](<02_Upload_a_JSON_data_file_to_your_wo.md>)
3. [Read the JSON data into a DataFrame](<03_Read_the_JSON_data_into_a_DataFram.md>)
4. [Print the first few rows of a DataFrame](<04_Print_the_first_few_rows_of_a_Data.md>)
5. [Run SQL queries, and write to and read from a table](<05_Run_SQL_queries_and_write_to_and_r.md>)
6. [Add columns and compute column values in a DataFrame](<06_Add_columns_and_compute_column_val.md>)
7. [Create a temporary view](<07_Create_a_temporary_view.md>)
8. [Perform statistical analysis on a DataFrame](<08_Perform_statistical_analysis_on_a.md>)
