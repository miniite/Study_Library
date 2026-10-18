---
id: "TOOLS/Databricks/MS_Learn/23_Developers/developers/01_Start_coding_in_the_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop on Databricks - Start coding in the workspace

[← overview](<_index.md>) · [Build custom apps and solutions →](<02_Build_custom_apps_and_solutions.md>) · section 1/5 of [Develop on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about Databricks APIs and tools for developing collaborative data science, data engineering, and data analysis solutions in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/](https://learn.microsoft.com/en-us/azure/databricks/developers/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Developing in the workspace is a great way to quickly get familiar with Databricks APIs. Databricks supports Python, SQL, Scala, R, and other developer-focused features in the workspace, including helpful tools and utilities.

Here are some ways to start:

- Read an overview and find links to tutorials for various scenarios for [Python](<../python/_index.md>), [Scala](<../scala.md>), and [R](<../sparkr/_index.md>). For a table of tools supported in various languages, see [Languages overview](<../languages.md>).
- Browse the [SQL language reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/) for a look at the depth and breadth of capabilities.
- Work through the [Tutorial: Load and transform data using Apache Spark DataFrames](<../../22_Apache_Spark/dataframes/_index.md>) in Python, Scala, or R to get an introduction to Spark APIs. Additional simple examples for PySpark are in [PySpark basics](<../../22_Apache_Spark/basics/_index.md>).
- Browse available [reference documentation](https://learn.microsoft.com/en-us/azure/databricks/reference/api), including the [REST API reference](https://docs.databricks.com/api/) which provides a good picture of Databricks objects that can also be created and modified with other tools.
- Install the [Python SDK](<../sdk_python/_index.md>) in a notebook and write a simple function.
- Move some files around using the [Databricks Utilities](<../databricks_utils/_index.md>) `fs` commands, to get familiar with using the `dbutils` utilities to manipulate the Databricks environment.
