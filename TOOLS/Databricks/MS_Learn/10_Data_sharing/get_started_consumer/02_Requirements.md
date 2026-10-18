---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/get_started_consumer/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces) - Requirements

[← Overview](<01_Overview.md>) · [Browse Databricks Marketplace listings →](<03_Browse_Databricks_Marketplace_list.md>) · section 2/8 of [Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to access data products in Databricks Marketplace. This article is intended for data consumers on Databricks workspaces that are enabled for Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To browse data product listings on Databricks Marketplace, you can use either of the following:

- The [Open Marketplace](https://marketplace.databricks.com).
- An Azure Databricks workspace.

To consume data products using a Databricks workspace that is enabled for Unity Catalog, you must have the following:

- An Azure Databricks account on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- An Azure Databricks workspace that is enabled for Unity Catalog (of course). See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).

  If you don't have one, you can get a free trial. Click **Try for free** on the [Open Marketplace](https://marketplace.databricks.com) and follow the prompts to start your trial.

  Important

  You don't need to enable all of your workspaces for Unity Catalog. You can create a new one and enable it for Unity Catalog, using that workspace to receive Marketplace data products. If this option is not available, use the Marketplace on external platforms option. See [Access data products in Databricks Marketplace using external platforms](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer-open).

  To learn how to enable a workspace for Unity Catalog, see [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).
- `USE MARKETPLACE ASSETS` privilege on the Unity Catalog metastore attached to the workspace. See [Privileges that apply only to OpenSharing or Databricks Marketplace](<../../27_Unity_Catalog/privileges_reference/_index.md>). This privilege is enabled for all users on all Unity Catalog metastores by default.

  If your admin has disabled this privilege, you can request that they grant it to you or that they grant you either of these:

  - `CREATE CATALOG` and `USE PROVIDER` permissions on the Unity Catalog metastore.
  - [Metastore admin role](<../../27_Unity_Catalog/admin_privileges/_index.md>).

  If you do not have any of these privileges, you can still view Marketplace listings but cannot access data products using Unity Catalog.

  For more information, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>) and [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>). See also [Disable Marketplace access](#revoke-use-assets).
- If you want to install an MCP server, you must have `USE CATALOG` and `USE SCHEMA` on the target catalog and schema, and `CREATE SERVICE` on the target schema.
