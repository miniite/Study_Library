---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sqldw"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft Azure Synapse

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Microsoft Azure Synapse (SQL Data Warehouse) data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to set up Lakehouse Federation to run federated queries on Azure Synapse (SQL Data Warehouse) data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>).

To connect to an Azure Synapse (SQL Data Warehouse) database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore:

- A *connection* to your Azure Synapse (SQL Data Warehouse) database.
- A *foreign catalog* that mirrors your Azure Synapse (SQL Data Warehouse) database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a connection](<02_Create_a_connection.md>)
3. [Create a foreign catalog](<03_Create_a_foreign_catalog.md>)
4. [Supported pushdowns](<04_Supported_pushdowns.md>)
5. [Data type mappings](<05_Data_type_mappings.md>)
