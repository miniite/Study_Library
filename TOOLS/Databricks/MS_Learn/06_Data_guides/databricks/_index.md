---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on another Databricks workspace

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on data that is in another Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks](https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to set up Lakehouse Federation to run federated queries on Databricks data in another Databricks workspace. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>).

Important

Databricks-to-Databricks Lakehouse Federation is a good tool for running queries on data managed by another Databricks workspace's Hive or AWS Glue metastore. For most other scenarios, other Azure Databricks workflows are more efficient:

- If Azure Databricks workspaces share the same Unity Catalog metastore, you can manage cross-workspace queries using standard Unity Catalog queries and data governance tools.
- If you want *read-only* access to data in a Databricks workspace attached to a different Unity Catalog metastore, whether in your Azure Databricks account or not, OpenSharing is a better choice.

There is no need to set up Lakehouse Federation in either of these scenarios.

To connect to a Databricks catalog in another workspace using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore:

- A cluster or SQL warehouse in a Databricks workspace.
- A *connection* to the cluster or SQL warehouse.
- A *foreign catalog* in your Unity Catalog metastore that mirrors the other Databricks catalog accessible from the cluster or SQL warehouse so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the data.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a connection](<02_Create_a_connection.md>)
3. [Create a foreign catalog](<03_Create_a_foreign_catalog.md>)
4. [Supported pushdowns](<04_Supported_pushdowns.md>)
