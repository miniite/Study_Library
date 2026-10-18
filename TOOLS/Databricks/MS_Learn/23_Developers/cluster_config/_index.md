---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration for Databricks Connect

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about configuring compute for Databricks Connect. Databricks Connect allows you to connect popular IDEs, notebook servers, and other custom applications to Azure Databricks clusters or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This page describes different ways of configuring a connection between Databricks Connect and your Azure Databricks [cluster](#cluster) or [serverless compute](#serverless).

Databricks Connect enables you to connect popular IDEs such as Visual Studio Code, PyCharm, RStudio Desktop, IntelliJ IDEA, notebook servers, and other custom applications to Azure Databricks clusters. See [Databricks Connect](<../databricks_connect_fba110.md>).

## Sections (read in order)

1. [Setup + Configure a connection to a cluster](<01_Setup_Configure_a_connection_to_a.md>)
2. [Setup + Configure a connection to a cluster - The `DatabricksSession` class's `remote()` method](<02_Setup_Configure_a_connection_to_a.md>)
3. [Setup + Configure a connection to a cluster - A Databricks configuration profile](<03_Setup_Configure_a_connection_to_a.md>)
4. [Setup + Configure a connection to a cluster - The `DATABRICKS_CONFIG_PROFILE` environment variable](<04_Setup_Configure_a_connection_to_a.md>)
5. [Setup + Configure a connection to a cluster - An environment variable for each configuration property](<05_Setup_Configure_a_connection_to_a.md>)
6. [Setup + Configure a connection to a cluster - A Databricks configuration profile named `DEFAULT`](<06_Setup_Configure_a_connection_to_a.md>)
7. [Configure a connection to serverless compute](<07_Configure_a_connection_to_serverle.md>)
