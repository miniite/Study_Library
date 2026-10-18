---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sparkr/01_Tutorials_Comparing_SparkR_and_spa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for R developers - Tutorials + Comparing SparkR and sparklyr

[← overview](<_index.md>) · [Manage code with notebooks and Databricks Git folders →](<02_Manage_code_with_notebooks_and_Dat.md>) · section 1/5 of [Azure Databricks for R developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to work with Apache Spark from R using SparkR, sparklyr, and RStudio in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/](https://learn.microsoft.com/en-us/azure/databricks/sparkr/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Tutorials

The following tutorials provide example code and notebooks to learn about common workflows. See [Import a notebook](<../../20_Notebooks/notebook_export_import.md#import-notebook>) for instructions on importing notebook examples into your workspace.

- [Tutorial: Analyze data with glm](<../../22_Apache_Spark/glm_tutorial.md>)
- [Tutorial: Create and manage Delta Lake tables](<../../21_Tables/tutorial/_index.md>)
- [Tutorial: Load and transform data using Apache Spark DataFrames](<../../22_Apache_Spark/dataframes/_index.md>)

Azure Databricks supports two APIs that provide an R interface to Apache Spark: [SparkR](https://spark.apache.org/docs/latest/sparkr.html) and [sparklyr](https://spark.rstudio.com/).

For a comparison of SparkR and sparklyr, see [Comparing SparkR and sparklyr](<../../22_Apache_Spark/sparkr_vs_sparklyr.md>).

### SparkR

Important

SparkR in Databricks is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver#platform-feature-lifecycle) in Databricks Runtime 16.0 and above. Databricks recommends migrating to [sparklyr](<../../22_Apache_Spark/sparklyr.md>). See [Migrate from SparkR to sparklyr](<../../22_Apache_Spark/sparkr_migration/_index.md>).

SparkR is an R interface to Apache Spark that provides a distributed data frame implementation. SparkR supports operations like selection, filtering, and aggregation (similar to R data frames) but on large datasets. The following articles provide an introduction to [SparkR](https://spark.apache.org/docs/latest/sparkr.html).

- [SparkR overview](<../../22_Apache_Spark/overview.md>)
- [Tutorial: Analyze data with glm](<../../22_Apache_Spark/glm_tutorial.md>)

### sparklyr

sparklyr is an R interface to Apache Spark that provides functionality similar to [dplyr](https://spark.rstudio.com/guides/dplyr.html), `broom`, and [DBI](https://spark.rstudio.com/get-started/prepare-data.html#using-sql). The following article provides an introduction to [sparklyr](https://rdocumentation.org/packages/sparklyr).

- [sparklyr](<../../22_Apache_Spark/sparklyr.md>)

### Work with DataFrames and tables in R

The following article describes how to use R, SparkR, sparklyr, and dplyr to work with R data.frames, Spark DataFrames, and Spark tables in Azure Databricks.

- [Work with DataFrames and tables in R](<../../22_Apache_Spark/dataframes_tables/_index.md>)
