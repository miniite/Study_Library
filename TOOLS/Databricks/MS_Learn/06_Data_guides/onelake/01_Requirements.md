---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/onelake/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable OneLake catalog federation - Requirements

[← overview](<_index.md>) · [Set up catalog federation →](<02_Set_up_catalog_federation.md>) · section 1/3 of [Enable OneLake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to enable OneLake federation to directly access Lakehouse and Warehouse data. Enable Unity Catalog to govern tables stored in OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake](https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must meet the following requirements to run federated queries on OneLake using catalog federation:

Workspace requirements:

- Workspace enabled for Unity Catalog.

Compute requirements:

- Network connectivity from your compute resource to the target database systems. See [Networking recommendations for Lakehouse Federation](<../networking.md>).
- Azure Databricks compute must use Databricks Runtime 18.0 or above and standard access mode.
- SQL warehouses must use 2025.40 or above.

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` and `CREATE STORAGE CREDENTIAL` privileges on the Unity Catalog metastore attached to the workspace.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore and be either the owner of the connection or have the `CREATE FOREIGN CATALOG` privilege on the connection.

Additional permission requirements are specified in each task-based section that follows.

- You must have permissions to create resources in Azure, configure access in Fabric, and manage Unity Catalog in Azure Databricks.
- Supported authentication methods:
  - Azure Managed Identity via an Access Connector for Azure Databricks
  - Azure service principal

Fabric tenant and workspace settings:

- A Fabric administrator must enable the **Service principals can call Fabric public APIs** tenant setting. This allows managed identities and service principals to authenticate with Fabric. For more information, see [Service principal tenant setting](https://learn.microsoft.com/en-us/rest/api/fabric/articles/identity-support#service-principal-tenant-setting).
- A Fabric administrator must enable the **Allow apps running outside of Fabric to access data via OneLake** tenant setting. This allows Azure Databricks to connect to OneLake storage. For more information, see [Allow apps running outside of Fabric to access data via OneLake](https://learn.microsoft.com/en-us/fabric/onelake/security/get-started-security#allow-apps-running-outside-of-fabric-to-access-data-via-onelake).
- A Fabric administrator must enable the **Use short-lived user-delegated SAS tokens** tenant setting. This setting allows OneLake to issue the short-lived, Entra-backed SAS tokens that Azure Databricks uses to read OneLake data. For more information, see [OneLake shared access signatures](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shared-access-signature-overview).
- In the Fabric workspace that contains your data, **Authenticate with OneLake user-delegated SAS tokens** must be enabled. Navigate to **Workspace settings** > **Delegated settings** > **OneLake settings** to enable this setting.

The following Fabric data items are supported:

- Fabric Lakehouse
- Fabric Warehouse
