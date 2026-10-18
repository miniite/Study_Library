---
id: "TOOLS/Databricks/MS_Learn/23_Developers/hosted_rstudio_server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Databricks-hosted RStudio Server

**Learn page, split into 4 sections** · `upgrade-and-migration-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks-hosted RStudio Server is deprecated. Learn about how you might be impacted and alternative solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server](https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks-hosted RStudio Server is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver) and is only available on Databricks Runtime versions 15.4 and below. For other options, see [Alternatives to hosted RStudio Server](#alternatives).

Use your web browser to sign in to your Azure Databricks workspace and then connect to an Azure Databricks compute that has [RStudio Server](https://www.rstudio.com/products/rstudio/#rstudio-server) installed, within that workspace.

For hosted RStudio Server, you can use the Open Source (OS) edition or RStudio Workbench (previously RStudio Server Pro) edition on Azure Databricks. If you want to use RStudio Workbench (RStudio Server Pro), you must transfer your existing RStudio Workbench (RStudio Server Pro) license to Azure Databricks. See [RStudio Workbench (formerly RStudio Server Pro)](#rsp).

Databricks recommends that you use Databricks Runtime for Machine Learning (Databricks Runtime ML) on Azure Databricks compute with RStudio Server to reduce compute start times. Databricks Runtime ML includes an unmodified version of the RStudio Server Open Source Edition package. The source code for this package can be found on [GitHub](https://github.com/rstudio/rstudio/). The following table lists the version of RStudio Server Open Source Edition preinstalled on Databricks Runtime ML versions.

| Databricks Runtime for ML Version | RStudio Server Version |
| --- | --- |
| Databricks Runtime 9.1 LTS ML and 10.4 LTS ML | 1.4 |

## Sections (read in order)

1. [RStudio Server Open Source (OS)](<01_RStudio_Server_Open_Source_OS.md>)
2. [RStudio Workbench (formerly RStudio Server Pro)](<02_RStudio_Workbench_formerly_RStudio.md>)
3. [RStudio Server FAQ](<03_RStudio_Server_FAQ.md>)
4. [Alternatives to hosted RStudio Server](<04_Alternatives_to_hosted_RStudio_Ser.md>)
