---
id: "TOOLS/Databricks/MS_Learn/23_Developers/shiny/02_Shiny_on_hosted_RStudio_Server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shiny on Azure Databricks - Shiny on hosted RStudio Server

[← Shiny inside R notebooks](<01_Shiny_inside_R_notebooks.md>) · [Use Apache Spark inside Shiny apps →](<03_Use_Apache_Spark_inside_Shiny_apps.md>) · section 2/4 of [Shiny on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to develop interactive applications on Azure Databricks using the Shiny package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny](https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks-hosted RStudio Server is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver) and is only available on Databricks Runtime versions 15.4 and below. For other options, see [Alternatives to hosted RStudio Server](<../hosted_rstudio_server/_index.md>).

### Requirements

- [Hosted RStudio Server](<../hosted_rstudio_server/_index.md>).

Important

With RStudio Server Pro, you must disable proxied authentication.
Make sure `auth-proxy=1` is not present inside `/etc/rstudio/rserver.conf`.

### Get started

1. Open RStudio on Azure Databricks.
2. In RStudio, import the Shiny package and run the example app `01_hello` as follows:

   ```r
   > library(shiny)
   > runExample("01_hello")

   Listening on http://127.0.0.1:3203
   ```

   A new window appears, displaying the Shiny application.

   ![First Shiny app](<../../_media/shiny_01_hello_87a021_a2cf75.png>)

### Run a Shiny app from an R script

To run a Shiny app from an R script, open the R script in the RStudio editor and click the **Run App** button on the top right.

![Shiny run App](<../../_media/shiny_run_app_e04b11_b296b4.png>)
