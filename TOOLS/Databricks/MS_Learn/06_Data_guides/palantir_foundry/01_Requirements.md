---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/palantir_foundry/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Palantir Foundry catalog federation - Requirements

[← overview](<_index.md>) · [Step 1: Create a connection →](<02_Step_1_Create_a_connection.md>) · section 1/5 of [Palantir Foundry catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Palantir Foundry catalog federation lets Unity Catalog govern Palantir Foundry Iceberg tables and query them directly from cloud storage on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Review the following requirements before you set up Palantir Foundry catalog federation.

Workspace requirements:

- The workspace must be enabled for Unity Catalog. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).
- Because this feature is in Public Preview, a workspace admin must enable it from the **Workspace Previews** page. See  [Manage workspace-level previews](<../../25_Administration/manage_previews.md#workspace>).

Compute requirements:

- Azure Databricks compute must use Databricks Runtime 18 or above.
- SQL warehouses must be pro or serverless.
- Dedicated clusters (formerly single-user clusters) are not supported.

Networking requirements:

- The Azure Databricks egress IP ranges for both the control plane and the data plane must be allowlisted in Palantir Foundry. See [Configuring ingress in Foundry](https://www.palantir.com/docs/foundry/administration/configure-ingress) and [Networking recommendations for Lakehouse Federation](<../networking.md>).

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore. You must also own the connection or have the `CREATE FOREIGN CATALOG` privilege on it.

Palantir Foundry requirements:

- The Palantir Foundry tables must be [Iceberg tables](https://www.palantir.com/docs/foundry/data-integration/iceberg-tables).
- A Palantir Foundry [third-party application](https://www.palantir.com/docs/foundry/platform-security-third-party/register-3pa) for authentication. Configure the application according to the authentication method:
  - **OAuth User to Machine (U2M)**:
    - The application must support the `api:iceberg-read` and `offline_access` scopes.
    - The application must have the OAuth redirect URL `https://<databricks-workspace-url>/login/oauth/lakehousefederation.html` configured, where `<databricks-workspace-url>` is the hostname of your workspace.
    - The user who authenticates the connection must have access to the federated [root folder](#root-folder).
  - **OAuth Machine to Machine (M2M)**:
    - The application must support the client credentials grant and the `api:iceberg-read` scope.
    - The service user behind the application must have access to the federated [root folder](#root-folder).
