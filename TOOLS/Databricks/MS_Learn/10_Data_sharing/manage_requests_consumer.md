---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_requests_consumer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-consumer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage shared Databricks Marketplace data products

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-consumer)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage data products that are shared with you through Databricks Marketplace. This article is intended for data consumers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-consumer](https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-consumer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to manage data products that are shared with you through Databricks Marketplace and your pending requests for access to data products. This article is intended for data consumers.

To learn how to request and access data products in Databricks Marketplace, see [Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces)](<get_started_consumer/_index.md>).

## Requirements

To manage data products that have been shared with you, you must have the `CREATE CATALOG` and `USE PROVIDER` permissions on the Unity Catalog metastore attached to your workspace, or the [metastore admin role](<../27_Unity_Catalog/admin_privileges/_index.md>).

To get these privileges, ask your Databricks account admin or metastore admin to grant them to you. For more information, see [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

If your workspace was enabled for Unity Catalog automatically, the workspace admin has these permissions and can grant them to other users. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).

## View request status

If you have requested a data product that requires provider approval, you can view request status in the Marketplace UI:

1. Log into your Azure Databricks workspace.

   For required permissions, see [Requirements](#requirements).
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **My requests**.
4. On the **Requests** tab, view all requests and their current review status: **Pending**, **Fulfilled**, and **Denied**, along with the requested and reviewed dates.

Transactions that are ongoing between you and a data provider occur outside of the Databricks Marketplace system. Details of those transactions are not captured here.

## View and access installed data products

To view installed data products and access them in Catalog Explorer:

1. Log into your Azure Databricks workspace.

   For required permissions, see [Requirements](#requirements).
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **My requests**.
4. On the **Installed data products** page, you can view all installed data products.

   To view details about a specific product, such as provider info, documentation, terms, and sample notebooks, click the product name.

   To view the shared data in Catalog Explorer, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the end of the data product row, and select **View data**.

## Work with installed data products

Each Marketplace dataset is shared with you in a read-only catalog. Catalogs are the top-level container for data managed by Unity Catalog in Azure Databricks.

For detailed information about accessing and granting permissions on shared catalogs, see [Access the shared data using Unity Catalog](<get_started_consumer/_index.md>).

To learn how to access shared notebooks, see [View sample notebooks](<get_started_consumer/_index.md>)

For more information about the data object hierarchy in Unity Catalog, see [Database objects in Azure Databricks](<../06_Data_guides/database_objects.md>).

## Delete installed data products

When you remove an installed data product, the shared catalog is deleted from your workspace. Remember to update or delete any queries, dashboards, or notebooks that depend on the data in that catalog.

To remove an installed data product:

1. Log into your Azure Databricks workspace.

   For required permissions, see [Requirements](#requirements).
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **My requests**.
4. On the **Installed data products** tab, find the data product you want to delete and click the product name.
5. On the product detail page, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Open** button and select **Uninstall product**.
6. On the confirmation dialog, type the repository's name (which is displayed in the sentence immediately above the confirmation field).
7. Click **Confirm and uninstall**.
