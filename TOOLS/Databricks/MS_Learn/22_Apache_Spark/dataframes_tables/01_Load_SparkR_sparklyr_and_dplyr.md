---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes_tables/01_Load_SparkR_sparklyr_and_dplyr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with DataFrames and tables in R - Load SparkR, sparklyr, and dplyr

[← overview](<_index.md>) · [Upload a JSON data file to your workspace →](<02_Upload_a_JSON_data_file_to_your_wo.md>) · section 1/8 of [Work with DataFrames and tables in R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to use R, SparkR, sparklyr, and dplyr to work with R data.frames, Spark DataFrames, and tables in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables](https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SparkR, sparklyr, and dplyr packages are included in the Databricks Runtime that is installed on Azure Databricks [clusters](<../../18_Compute/configure/_index.md>). Therefore, you do not need to call the usual `install.package` before you can begin call these packages. However, you must still load these packages with `library` first. For example, from within an R [notebook](<../../20_Notebooks/notebooks_manage.md#create-a-notebook>) in an Azure Databricks workspace, run the following code in a notebook cell to load SparkR, sparklyr, and dplyr:

```r
library(SparkR)
library(sparklyr)
library(dplyr)
```

## Connect sparklyr to a cluster

After you load sparklyr, you must call `sparklyr::spark_connect` to connect to the cluster, specifying the `databricks` connection method. For example, run the following code in a notebook cell to connect to the cluster that hosts the notebook:

```
sc <- spark_connect(method = "databricks")
```

In contrast, an Azure Databricks notebook already establishes a `SparkSession` on the cluster for use with SparkR, so you do not need to call `SparkR::sparkR.session` before you can begin calling SparkR.
