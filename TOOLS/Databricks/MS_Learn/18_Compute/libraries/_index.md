---
id: "TOOLS/Databricks/MS_Learn/18_Compute/libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install libraries

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/libraries/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to make third-party or custom code available in Databricks using libraries. Learn about the different modes for installing libraries on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/](https://learn.microsoft.com/en-us/azure/databricks/libraries/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This section doesn't apply to compute that [manages dependencies with environments](<../environments_mode/_index.md>). On that compute, you manage dependencies with base environments instead of cluster libraries.

To make third-party or custom code available to notebooks and jobs running on your compute resources, you can install a library. Libraries can be written in Python, Java, Scala, and R. You can upload Python, Java, and Scala libraries and point to external packages in PyPI, Maven, and CRAN repositories.

Azure Databricks includes many common libraries in Databricks Runtime. To see which libraries are included in Databricks Runtime, look at the **System Environment** subsection of the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for your Databricks Runtime version.

Note

Microsoft Support helps isolate and resolve issues related to libraries installed and maintained by Azure Databricks. For third-party components, including libraries, Microsoft provides commercially reasonable support to help you further troubleshoot issues. Microsoft Support assists on a best-effort basis and might be able to resolve the issue. For open source connectors and projects hosted on Github, we recommend that you file issues on Github and follow up on them. Development efforts such as shading jars or building Python libraries are not supported through the standard support case submission process: they require a consulting engagement for faster resolution. Support might ask you to engage other channels for open-source technologies where you can find deep expertise for that technology. There are several community sites; two examples are the [Microsoft Q&A page for Azure Databricks](https://learn.microsoft.com/en-us/answers/topics/azure-databricks.html) and [Stack Overflow](https://stackoverflow.com/).

## Sections (read in order)

1. [Compute-scoped libraries](<01_Compute_scoped_libraries.md>)
2. [Notebook-scoped libraries](<02_Notebook_scoped_libraries.md>)
3. [Python environment management](<03_Python_environment_management.md>)
4. [Python library precedence](<04_Python_library_precedence.md>)
