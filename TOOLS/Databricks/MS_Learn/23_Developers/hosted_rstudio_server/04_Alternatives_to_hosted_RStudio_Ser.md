---
id: "TOOLS/Databricks/MS_Learn/23_Developers/hosted_rstudio_server/04_Alternatives_to_hosted_RStudio_Ser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Databricks-hosted RStudio Server - Alternatives to hosted RStudio Server

[← RStudio Server FAQ](<03_RStudio_Server_FAQ.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect to a Databricks-hosted RStudio Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Databricks-hosted RStudio Server is deprecated. Learn about how you might be impacted and alternative solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server](https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks will continue supporting hosted RStudio Server on [Databricks runtimes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) 15.4 and below until their end-of-support. For example, Databricks Runtime 15.4 LTS will continue to support hosted RStudio Server until August 19th, 2027.

If you need more time to migrate, you can continue using the hosted RStudio Server until your runtime's end-of-support date. Upgrading to a newer LTS runtime, like 15.4, will extend your support period.

### Alternative 1: Posit Workbench

In partnership with Databricks, Posit PBC provides a [Posit Workbench native integration for Databricks](https://docs.posit.co/ide/server-pro/user/rstudio-pro/guide/databricks.html).

The integration allows you connect to Databricks compute from RStudio Pro, and includes features such as support for Unity Catalog and managed Databricks OAuth credentials.

### Alternative 2: RStudio Desktop

Connect [RStudio Desktop](<../rstudio.md>) to an Azure Databricks compute resource or SQL warehouse from your local development machine.

You can use either [Databricks Connect](<../databricks_connect_fba110.md>) through [sparklyr](https://spark.posit.co/deployment/databricks-connect.html), or the [Databricks ODBC driver](<../odbc.md>) through the [odbc R package](https://CRAN.R-project.org/package=odbc). This method also supports Unity Catalog.

### Alternative 3: Databricks notebooks

Use [R on Databricks notebooks](<../../20_Notebooks/notebooks.md>) for an interactive development experience that's integrated with the rest of the Databricks platform.
