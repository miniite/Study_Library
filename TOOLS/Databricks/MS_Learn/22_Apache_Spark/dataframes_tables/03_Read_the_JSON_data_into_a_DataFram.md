---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes_tables/03_Read_the_JSON_data_into_a_DataFram"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with DataFrames and tables in R - Read the JSON data into a DataFrame

[← Upload a JSON data file to your workspace](<02_Upload_a_JSON_data_file_to_your_wo.md>) · [Print the first few rows of a DataFrame →](<04_Print_the_first_few_rows_of_a_Data.md>) · section 3/8 of [Work with DataFrames and tables in R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to use R, SparkR, sparklyr, and dplyr to work with R data.frames, Spark DataFrames, and tables in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables](https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `sparklyr::spark_read_json` to read the uploaded JSON file into a DataFrame, specifying the connection, the path to the JSON file, and a name for the internal table representation of the data. For this example, you must specify that the `book.json` file contains multiple lines. Specifying the columns' schema here is optional. Otherwise, sparklyr infers the columns' schema by default. For example, run the following code in a notebook cell to read the uploaded JSON file's data into a DataFrame named `jsonDF`:

```r
jsonDF <- spark_read_json(
  sc      = sc,
  name    = "jsonTable",
  path    = "/Volumes/my_catalog/my_schema/my_volume/books.json",
  options = list("multiLine" = TRUE),
  columns = c(
    author    = "character",
    country   = "character",
    imageLink = "character",
    language  = "character",
    link      = "character",
    pages     = "integer",
    title     = "character",
    year      = "integer"
  )
)
```
