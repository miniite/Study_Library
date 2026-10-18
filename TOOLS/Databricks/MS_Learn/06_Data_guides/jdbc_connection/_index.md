---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports connecting to external databases using JDBC. You can use a JDBC Unity Catalog connection to read and write to a data source with the [Spark Data Source API](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html) or Azure Databricks [Remote Query SQL API](<../remote_queries/_index.md>). The JDBC connection is a securable object in Unity Catalog that specifies the JDBC driver, the URL path, and credentials for accessing an external database. The JDBC connection is supported across Unity Catalog compute types, including serverless, standard clusters, dedicated clusters, and Databricks SQL.

## Sections (read in order)

1. [Benefits of using a JDBC connection + JDBC versus query federation](<01_Benefits_of_using_a_JDBC_connectio.md>)
2. [Why use JDBC versus PySpark data sources?](<02_Why_use_JDBC_versus_PySpark_data_s.md>)
3. [Requirements](<03_Requirements.md>)
4. [Authentication methods](<04_Authentication_methods.md>)
5. [Step 2: Create a JDBC connection](<05_Step_2_Create_a_JDBC_connection.md>)
6. [Step 3: Grant the `USE` privilege](<06_Step_3_Grant_the_USE_privilege.md>)
7. [Step 4: Query the data source](<07_Step_4_Query_the_data_source.md>)
8. [Limitations](<08_Limitations.md>)
9. [Network connectivity](<09_Network_connectivity.md>)
10. [FAQ](<10_FAQ.md>)
