---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft SQL Server

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up Lakehouse Federation to run federated queries on SQL Server data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>)

To connect to your SQL Server database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore (workspaces created after November 9, 2023 already have a Unity Catalog metastore provisioned automatically):

- A *connection* to your SQL Server database.
- A *foreign catalog* that mirrors your SQL Server database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

Lakehouse Federation supports SQL Server, Azure SQL Database, and Azure SQL Managed Instance.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a connection](<02_Create_a_connection.md>)
3. [Create a foreign catalog](<03_Create_a_foreign_catalog.md>)
4. [Supported pushdowns](<04_Supported_pushdowns.md>)
5. [Data type mappings](<05_Data_type_mappings.md>)
