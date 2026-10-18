---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_server/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft SQL Server - Requirements

[← overview](<_index.md>) · [Create a connection →](<02_Create_a_connection.md>) · section 1/5 of [Run federated queries on Microsoft SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace requirements:

- Workspace enabled for Unity Catalog. Workspaces created after November 9, 2023 are enabled for Unity Catalog automatically, including automatic metastore provisioning. You don't need to create a metastore manually unless your workspace predates automatic enablement and hasn't been enabled for Unity Catalog. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

Compute requirements:

- Network connectivity from your compute resource to the target database systems. See [Networking recommendations for Lakehouse Federation](<../networking.md>).
- Azure Databricks compute must use Databricks Runtime 13.3 LTS or above and **Standard** or **Dedicated** access mode.
- SQL warehouses must be pro or serverless and must use 2023.40 or above.

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CONNECTION` privilege by default.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore and be either the owner of the connection or have the `CREATE FOREIGN CATALOG` privilege on the connection. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CATALOG` privilege by default.

Additional permission requirements are specified in each task-based section that follows.

- If you plan to authenticate to SQL Server using Microsoft Entra ID, complete the setup in [Configure Microsoft Entra ID for SQL Server federation](<../sql_server_entra.md>).
