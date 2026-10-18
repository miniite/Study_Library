---
id: "TOOLS/Databricks/MS_Learn/23_Developers/r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for R

**Learn page, split into 3 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Connect for R. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers `sparklyr` integration with Databricks Connect for Databricks Runtime 13.0 and above. This integration is neither provided by Databricks nor directly supported by Databricks.

For questions, go to the [Posit Community](https://community.rstudio.com/).

To report issues, go to the [Issues](https://github.com/sparklyr/sparklyr/issues) section of the `sparklyr` repository in GitHub.

For more information, see [Databricks Connect v2](https://spark.rstudio.com/deployment/databricks-connect.html) in the `sparklyr` documentation.

Databricks Connect enables you to connect popular IDEs such as RStudio Desktop, notebook servers, and other custom applications to Azure Databricks clusters. See [Databricks Connect](<../databricks_connect_fba110.md>).

Note

Databricks Connect has limited compatibility with [Apache Spark MLlib](https://spark.apache.org/mllib/), because Spark MLlib uses RDDs, while Databricks Connect only supports the DataFrame API. To use all of sparklyr's Spark MLlib functions, use Databricks notebooks or the `db_repl` function of the [brickster package](https://databrickslabs.github.io/brickster/).

This article demonstrates how to quickly get started with Databricks Connect for R using `sparklyr` and [RStudio Desktop](https://posit.co/download/rstudio-desktop/).

- For Databricks Connect for Python, see [Databricks Connect for Python](<../python_f334b5.md>).
- For Databricks Connect for Scala, see [Databricks Connect for Scala](<../scala_be49f3.md>).

## Sections (read in order)

1. [Tutorial](<01_Tutorial.md>)
2. [Step 3: Add the Databricks Connect package and other dependencies](<02_Step_3_Add_the_Databricks_Connect.md>)
3. [Step 4: Set environment variables for the workspace URL, access token, and cluster ID](<03_Step_4_Set_environment_variables_f.md>)
