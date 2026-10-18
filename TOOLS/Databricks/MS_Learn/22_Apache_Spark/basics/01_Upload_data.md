---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/basics/01_Upload_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark basics - Upload data

[← overview](<_index.md>) · [Import data types →](<02_Import_data_types.md>) · section 1/6 of [PySpark basics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Discover everything you need to know to quickly start using PySpark.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics](https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some examples in this article use Databricks-provided sample data to demonstrate using DataFrames to load, transform, and save data. If you want to use your own data that is not yet in Databricks, you can upload it first and create a DataFrame from it. See [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table) and [Work with files in Unity Catalog volumes](<../../06_Data_guides/volume_files/_index.md>).

### About Databricks sample data

Databricks provides sample data in the `samples` catalog and in the `/databricks-datasets` directory.

- To access the sample data in the `samples` catalog, use the format `samples.<schema-name>.<table-name>`. This article uses tables in the `samples.tpch` schema, which contains data from a fictional business. The `customer` table contains information about customers, and `orders` contains information about orders placed by those customers.
- Use `dbutils.fs.ls` to explore data in `/databricks-datasets`. Use Spark SQL or DataFrames to query data in this location using file paths. To learn more about Databricks-provided sample data, see [Sample datasets](<../../06_Data_guides/databricks_datasets.md>).
