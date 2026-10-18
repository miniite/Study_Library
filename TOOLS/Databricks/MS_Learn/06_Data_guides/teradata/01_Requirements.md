---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/teradata/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Teradata - Requirements

[← overview](<_index.md>) · [Create an Azure Databricks connection →](<02_Create_an_Azure_Databricks_connect.md>) · section 1/5 of [Run federated queries on Teradata](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Teradata data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata](https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, make sure you meet the requirements in this section.

### Databricks requirements

Workspace requirements:

- Workspace enabled for Unity Catalog. Workspaces created after November 9, 2023 are enabled for Unity Catalog automatically, including automatic metastore provisioning. You don't need to create a metastore manually unless your workspace predates automatic enablement and hasn't been enabled for Unity Catalog. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

Compute requirements:

- Network connectivity from your compute resource to the target database systems. See [Networking recommendations for Lakehouse Federation](<../networking.md>).
- Azure Databricks compute must use Databricks Runtime 16.1 or above and **Standard** or **Dedicated** access mode.
- SQL warehouses must be pro or serverless and must use 2024.50 or above.

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CONNECTION` privilege by default.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore and be either the owner of the connection or have the `CREATE FOREIGN CATALOG` privilege on the connection. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CATALOG` privilege by default.

Additional permission requirements are specified in each task-based section that follows.

### Teradata authentication

Teradata connections in Azure Databricks Lakehouse Federation support only the TD2 authentication mechanism (the default Teradata authentication). TD2 authenticates users with a username and password managed by the Teradata database.

Other Teradata authentication mechanisms, such as LDAP, Kerberos, and TDNEGO, are not supported.

### Teradata TLS

- You can choose between `require`, `prefer`, `verify-ca`, `verify-full`, `disable` modes for SSL. The `prefer` mode relies on the server to enable encryption (the port number can be configured). If you are using TLS, any option will suffice (port will be 443) (`verify-ca` and `verify-full` hardens the connection's security, but requires more setup on the server side). Databricks recommends accepting SSL. If your server does not accept SSL , use the `disable` mode; using `require` to attempt SSL when unsupported introduces performance overhead. For more information, see [How to Secure Connections using TLS](https://docs.teradata.com/r/Enterprise_IntelliFlex_Lake_VMware/Teradata-Call-Level-Interface-Version-2-Reference-for-Workstation-Attached-Systems-20.00/How-to-Secure-Connections-using-TLS/Overview) in the Teradata documentation.
