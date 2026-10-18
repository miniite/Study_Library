---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/09_Use_Databricks_Connect_sparklyr_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - sparklyr and RStudio Desktop

[← Use Databricks Connect - SparkR and RStudio Desktop](<08_Use_Databricks_Connect_SparkR_and.md>) · [Use Databricks Connect - IntelliJ (Scala or Java) →](<10_Use_Databricks_Connect_IntelliJ_Sc.md>) · section 9/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can copy sparklyr-dependent code that you've developed locally using Databricks Connect and run it in an Azure Databricks notebook or hosted RStudio Server in your Azure Databricks workspace with minimal or no code changes.

#### In this section:

- [Requirements](#requirements)
- [Install, configure, and use sparklyr](#install-configure-and-use-sparklyr)
- [Resources](#resources)
- [sparklyr and RStudio Desktop limitations](#sparklyr-and-rstudio-desktop-limitations)

#### Requirements

- sparklyr 1.2 or above.
- Databricks Runtime 7.3 LTS or above with the matching version of Databricks Connect.

#### Install, configure, and use sparklyr

1. In RStudio Desktop, install sparklyr 1.2 or above from CRAN or install the latest master version from GitHub.

   ```r
   # Install from CRAN
   install.packages("sparklyr")

   # Or install the latest master version from GitHub
   install.packages("devtools")
   devtools::install_github("sparklyr/sparklyr")
   ```
2. Activate the Python environment with the correct version of Databricks Connect installed and run the following command in the terminal to get the `<spark-home-path>`:

   ```bash
   databricks-connect get-spark-home
   ```
3. Initiate a Spark session and start running sparklyr commands.

   ```r
   library(sparklyr)
   sc <- spark_connect(method = "databricks", spark_home = "<spark-home-path>")

   iris_tbl <- copy_to(sc, iris, overwrite = TRUE)

   library(dplyr)
   src_tbls(sc)

   iris_tbl %>% count
   ```
4. Close the connection.

   ```r
   spark_disconnect(sc)
   ```

#### Resources

For more information, see the sparklyr GitHub [README](https://github.com/sparklyr/sparklyr#connecting-through-databricks-connect).

For code examples, see [sparklyr](<../../22_Apache_Spark/sparklyr.md>).

#### sparklyr and RStudio Desktop limitations

The following features are unsupported:

- sparklyr streaming APIs
- sparklyr ML APIs
- broom APIs
- csv\_file serialization mode
- spark submit
