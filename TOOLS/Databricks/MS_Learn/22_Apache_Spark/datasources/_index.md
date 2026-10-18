---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/datasources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark custom data sources

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about PySpark custom data sources on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PySpark custom data sources are created using the [Python (PySpark) DataSource API](https://github.com/apache/spark/blob/c88fabfee41df1ca4729058450ec6f798641c936/python/docs/source/user_guide/sql/python_data_source.rst), which enables reading from custom data sources and writing to custom data sinks in Apache Spark using Python. You can use PySpark custom data sources to define custom connections to data systems and implement additional functionality to build out reusable data sources.

Spark includes built-in support for standard formats such as Delta, Iceberg, Parquet, JSON, CSV, and JDBC, but not for many other systems like REST APIs, Google Sheets, Hugging Face datasets, or proprietary internal services. The Python DataSource API fills this gap: you build connectors to these systems in pure Python, with no JVM-based connector development, and use them like any built-in Spark data source, including in Spark SQL.

Note

PySpark custom data sources require Databricks Runtime 15.4 LTS and above, or [serverless environment version 2](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/two).

## Sections (read in order)

1. [DataSource class](<01_DataSource_class.md>)
2. [Example 1: Create a PySpark DataSource for batch query](<02_Example_1_Create_a_PySpark_DataSou.md>)
3. [Example 2: Write to a custom data sink in a batch query](<03_Example_2_Write_to_a_custom_data_s.md>)
4. [Example 3: Create a PySpark GitHub DataSource using variants](<04_Example_3_Create_a_PySpark_GitHub.md>)
5. [Example 4: Create PySpark DataSource for streaming read and write](<05_Example_4_Create_PySpark_DataSourc.md>)
6. [Example 5: Create a Google BigQuery streaming connector](<06_Example_5_Create_a_Google_BigQuery.md>)
7. [Example 6: Authenticate with an external API](<07_Example_6_Authenticate_with_an_ext.md>)
