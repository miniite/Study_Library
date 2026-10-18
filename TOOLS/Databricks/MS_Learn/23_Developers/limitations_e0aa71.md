---
id: "TOOLS/Databricks/MS_Learn/23_Developers/limitations_e0aa71"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Limitations with Databricks Connect for Scala

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the limitations with Databricks Connect for Scala. Databricks Connect allows you to connect popular applications to Azure Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/limitations](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article lists limitations with Databricks Connect for Scala. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks compute resources. See [Databricks Connect](<databricks_connect_fba110.md>). For the Python version of this article, see [Limitations with Databricks Connect for Python](<limitations.md>).

Important

Depending on the version of Scala, Java, Databricks Runtime, and Databricks Connect that you are using, there may be version requirements for some features. See [Requirements](<install_be563c.md#requirements>).

## Feature availability

Not available on Databricks Connect for Databricks Runtime 13.3 LTS and below:

- Streaming `foreachBatch`
- Creating DataFrames with an unresolved logical plan larger than 128 MB. This limit applies to the plan size, not the data itself.
- Long queries over 3600 seconds
- Scalar UDFs on compute resources that use dedicated access mode (formerly single user)

Not available:

- Databricks Utilities: `credentials`, `library`, `notebook workflow`, `widgets`
- Spark Context
- RDDs
- `CREATE TABLE <table-name> AS SELECT` (instead, use `spark.sql("SELECT ...").write.saveAsTable("table")`)
- Changing the log4j log level through `SparkContext`
- Distributed ML training
- Synchronizing the local development environment with the remote compute resource
