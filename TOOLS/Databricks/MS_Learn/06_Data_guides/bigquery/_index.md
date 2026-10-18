---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up Lakehouse Federation to run federated queries on BigQuery data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>)

To connect to your BigQuery database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore (workspaces created after November 9, 2023 already have a Unity Catalog metastore provisioned automatically):

- A *connection* to your BigQuery database.
- A *foreign catalog* that mirrors your BigQuery database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Required endpoints and connectivity checks](<02_Required_endpoints_and_connectivit.md>)
3. [Create a connection](<03_Create_a_connection.md>)
4. [Create a foreign catalog](<04_Create_a_foreign_catalog.md>)
5. [Materialization](<05_Materialization.md>)
6. [Read BigQuery external tables](<06_Read_BigQuery_external_tables.md>)
7. [Supported pushdowns](<07_Supported_pushdowns.md>)
8. [Data type mappings](<08_Data_type_mappings.md>)
