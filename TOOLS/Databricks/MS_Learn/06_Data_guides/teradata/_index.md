---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/teradata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Teradata

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Teradata data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata](https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up Lakehouse Federation to run federated queries on Teradata data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>)

To connect to your Teradata database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore (workspaces created after November 9, 2023 already have a Unity Catalog metastore provisioned automatically):

- A *connection* to your Teradata database.
- A *foreign catalog* that mirrors your Teradata database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create an Azure Databricks connection](<02_Create_an_Azure_Databricks_connect.md>)
3. [Create a foreign catalog](<03_Create_a_foreign_catalog.md>)
4. [ANSI compliance](<04_ANSI_compliance.md>)
5. [Supported pushdowns](<05_Supported_pushdowns.md>)
