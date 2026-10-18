---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f334b5"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Python

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Connect for Python. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

Databricks Connect enables you to connect popular IDEs such as PyCharm, notebook servers, and other custom applications to Azure Databricks compute. See [Databricks Connect](<databricks_connect_fba110.md>).

- For Databricks Connect for Scala, see [Databricks Connect for Scala](<scala_be49f3.md>).
- For Databricks Connect for R, see [Databricks Connect for R](<r/_index.md>).

## Get started

To get started with Databricks Connect for Python:

- Confirm that your workspace and local development environment meet the Databricks Connect requirements and choose a Databricks Connect package version that is compatible with your configuration. See [Databricks Connect usage requirements](<requirements.md>).
- Install Databricks Connect. See [Install Databricks Connect for Python](<install_44c0b6.md>).
- Walk through a Databricks Connect for Python tutorial, either [Tutorial: Run code from PyCharm on classic compute](<tutorial_cluster.md>) or [Tutorial: Run Python code on serverless compute](<tutorial_serverless.md>).

## Additional resources

To learn more about Databricks Connect, see the following:

- To configure compute, see [Compute configuration for Databricks Connect](<cluster_config/_index.md>).
- Use Databricks Connect with other IDEs, notebook servers, and the [Spark shell](<spark_shell.md>).
- For simple code examples, see [Code examples for Databricks Connect for Python](<examples.md>).
- To view more complex code examples, see the [example applications for Databricks Connect](https://github.com/databricks-demos/dbconnect-examples) repository in GitHub, specifically:
  - [A simple ETL application](https://github.com/databricks-demos/dbconnect-examples/tree/main/python/ETL)
  - [An interactive data application based on Plotly](https://github.com/databricks-demos/dbconnect-examples/tree/main/python/Plotly)
  - [An interactive data application based on Plotly and PySpark AI](https://github.com/databricks-demos/dbconnect-examples/tree/main/python/Plotly-AI)
- To use Databricks Utilities with Databricks Connect, see [Databricks Utilities with Databricks Connect for Python](<databricks_utilities.md>).
- To migrate from Databricks Connect for Databricks Runtime 12.2 LTS and below to Databricks Connect for Databricks Runtime 13.3 LTS and above, see [Migrate to Databricks Connect for Python](<migrate.md>).
- See also information about [troubleshooting](<troubleshooting_8ea652.md>) and [limitations](<limitations.md>).
