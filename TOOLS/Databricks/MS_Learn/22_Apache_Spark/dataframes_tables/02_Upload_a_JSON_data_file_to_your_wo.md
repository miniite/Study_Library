---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes_tables/02_Upload_a_JSON_data_file_to_your_wo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with DataFrames and tables in R - Upload a JSON data file to your workspace

[← Load SparkR, sparklyr, and dplyr](<01_Load_SparkR_sparklyr_and_dplyr.md>) · [Read the JSON data into a DataFrame →](<03_Read_the_JSON_data_into_a_DataFram.md>) · section 2/8 of [Work with DataFrames and tables in R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to use R, SparkR, sparklyr, and dplyr to work with R data.frames, Spark DataFrames, and tables in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables](https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many of the code examples in this article are based on data in a specific location in your Azure Databricks workspace, with specific column names and data types. The data for this code example originates in a JSON file named `book.json` from within GitHub. To get this file and upload it to your workspace:

1. Go to the [books.json](https://github.com/benoitvallon/100-best-books/blob/master/books.json) file on GitHub and use a text editor to copy its contents to a file named `books.json` somewhere on your local machine.
2. In your Azure Databricks workspace sidebar, click **Catalog**.
3. Click **Create > Upload to volume**.
4. In the **Upload files** dialog, drop the `books.json` file from your local machine to the **Drop files to upload** box. Or select **click to browse**, and browse to the `books.json` file from your local machine.
5. Select a **Destination volume** and click **Upload**.

Copy the volume file path, for example, `/Volumes/my_catalog/my_schema/my_volume/books.json`.
