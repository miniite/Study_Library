---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_listings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-listings"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage existing Databricks Marketplace listings

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-listings)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to edit, unpublish, delete, and revoke access to Databricks Marketplace listings and listed data products. This article is intended for data providers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-listings](https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-listings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to edit, unpublish, delete, and revoke access to Databricks Marketplace listings and listed data products. It is intended for data providers.

## Requirements

You must be a Marketplace admin to manage provider listings. See [Assign the Marketplace admin role](<become_provider/_index.md>).

## Edit a Marketplace listing

To edit an existing listing:

1. Log into your Azure Databricks workspace.
2. In the sidebar, click the ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace** icon.
3. On the upper-right corner of the Marketplace page, click **Provider console**.
4. On the **Listings** tab, find the listing you want to modify, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the end of the listing row, and select **Edit**.

You cannot change an instantly available listing to one that requires approval, or vice versa.

## Unpublish a data product

If you want to remove a listing from the Marketplace UI and disable consumer access requests, you can unpublish it. The listing remains in your workspace in unpublished status, available to be relisted. Any pending requests are deleted.

To unpublish a listing:

1. Log into your Azure Databricks workspace.
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **Provider console**.
4. On the **Listings** tab, find the listing you want to unpublish, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the end of the listing row, and select **Unpublish listing**.

## Delete a data product

If you want to remove a listing from the Marketplace UI, disable consumer access requests, and remove it from your own workspace, you can delete it. You will not be able to relist it. Underlying shares in your workspace are not deleted. Consumers who already have access to the data product in their workspace will continue to have access to the shared data product unless you revoke access to the underlying OpenSharing share.

To delete a listing:

1. Log into your Azure Databricks workspace.
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **Provider console**.
4. On the **Listings** tab, find the listing you want to unpublish, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the end of the listing row, and select **Delete**.

## Revoke a consumer's access to a data product

To revoke a consumer's access to a data product:

1. Log into your Azure Databricks workspace.
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **Provider console**.
4. On the **Consumer requests** tab under **All other requests**, click the request that you want to revoke access to.
5. Click **Revoke consumer access**.

Note

If you revoke a consumer's access to a data product that you have already shared with them, and your listing for that product is still live, the consumer will continue to see the data product as installed on the **My requests** page of the Databricks Marketplace in their workspace, but they will be unable to access the data and unable to request that data product from that listing from that workspace again.
