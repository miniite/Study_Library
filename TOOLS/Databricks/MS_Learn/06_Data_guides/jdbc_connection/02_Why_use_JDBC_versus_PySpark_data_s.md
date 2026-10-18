---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/02_Why_use_JDBC_versus_PySpark_data_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Why use JDBC versus PySpark data sources?

[← Benefits of using a JDBC connection + JDBC versus query federation](<01_Benefits_of_using_a_JDBC_connectio.md>) · [Requirements →](<03_Requirements.md>) · section 2/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[PySpark data sources](<../../22_Apache_Spark/datasources/_index.md>) are an alternative to the JDBC Spark data source.

**Use a JDBC connection:**

- If you want to use the built-in Spark JDBC support.
- If you want to use an out-of-the-box JDBC driver that already exists.
- If you need Unity Catalog governance at the connection level.
- If you want to connect from any Unity Catalog compute type: serverless, standard, dedicated, SQL API.
- If you want to use your connection with Python, Scala, and SQL APIs.

**Use a PySpark data source:**

- If you want to have the flexibility to develop and design your Spark data source or data sink using Python.
- If you only use it in notebooks or PySpark workloads.
- If you want to implement custom partitioning logic.

Neither JDBC nor PySpark data sources expose statistics to the query optimizer to help select the order of operations.

## How it works

To connect to a data source using a JDBC connection, install the JDBC driver on Spark compute. The connection enables you to specify and install the JDBC driver in an isolated sandbox accessible by Spark compute to ensure Spark security and Unity Catalog governance. For more information about sandboxing, see [How does Databricks enforce user isolation?](<../../18_Compute/lakeguard.md>).
