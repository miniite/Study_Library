---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/03_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Requirements

[← Why use JDBC versus PySpark data sources?](<02_Why_use_JDBC_versus_PySpark_data_s.md>) · [Authentication methods →](<04_Authentication_methods.md>) · section 3/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a JDBC connection with the Spark Data Source API on serverless and standard clusters, you must first meet the following requirements:

**Workspace requirements:**

- A Azure Databricks workspace enabled for Unity Catalog

**Compute requirements:**

- Network connectivity from your compute resource to the target database system. See [Network connectivity](#network-connectivity).
- Azure Databricks compute must use serverless, or Databricks Runtime 17.3 LTS or above on standard mode or dedicated access mode. JDBC connections are generally available in Databricks Runtime 19 and above, and in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) in Databricks Runtime 17.3 LTS through Databricks Runtime 18 LTS. Databricks recommends that Public Preview users migrate to Databricks Runtime 19 or above.
- SQL warehouses must be pro or serverless and must use 2025.40 or above.
- For serverless SQL warehouses, the **Enable networking for isolated workloads in Serverless SQL Warehouses** preview must be enabled. See [Manage previews](<../../25_Administration/manage_previews.md>).

**Permissions required:**

- To create a connection, you must have the `CREATE CONNECTION` privilege on the metastore attached to the workspace.
- `CREATE` or `MANAGE` access to a Unity Catalog volume by the connection creator.
- Volume access by the user querying the connection.
