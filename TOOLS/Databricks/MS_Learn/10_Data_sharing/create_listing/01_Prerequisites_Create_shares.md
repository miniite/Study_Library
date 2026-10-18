---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_listing/01_Prerequisites_Create_shares"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Marketplace listing - Prerequisites + Create shares

[← overview](<_index.md>) · [Share data products from storage behind a firewall →](<02_Share_data_products_from_storage_b.md>) · section 1/5 of [Create a Marketplace listing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to create shares and Databricks Marketplace listings for your data products, including datasets, MCP server, and Git repository listings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing](https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

You or your Azure Databricks administrator has completed the Databricks Marketplace provider setup process:

- Sign up to become a Databricks Marketplace provider, public or private
- Create a Marketplace provider profile
- Have the Marketplace admin role assigned to you

For more information, see [Become a Databricks Marketplace provider](<../become_provider/_index.md>).

Note

To list a data product that is free and instantly available to consumers, you must include a share when you create the listing. Listings that require you to approve a consumer request, on the other hand, don't require that you include a share in the listing. You can create the share later, after any business agreements are complete and you've approved the consumer's request. If that's what you want to do, skip ahead to [Create a listing](#create-listing).

After you have an Azure Databricks account enabled for OpenSharing and an Azure Databricks workspace enabled for Unity Catalog, you can create the *shares* that you use to share your data in the Marketplace.

A share is an OpenSharing object. It's a collection of tables, views, volumes, and AI models that are shareable and securable as a unit. Tables can be shared with any consumer. Volumes, AI models, and notebooks can only be shared with consumers who have access to a Azure Databricks workspace that is enabled for Unity Catalog.

1. Add data tables, views, or volumes to your Unity Catalog metastore.

   To learn how to create these data assets in Unity Catalog, see:

   - [Azure Databricks tables](<../../21_Tables/tables.md>)
   - [Create and manage views](<../../06_Data_guides/create_views.md>)
   - [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>)
2. Create a share and add these data assets to the share.

   To learn how to create and update shares, including permissions required, see [Create shares for OpenSharing](<../create_share/_index.md>).

After your share is created, you can create or update a Marketplace listing that references it.

### Notebook example: Sample notebook

In addition to tables, volumes, and views, Databricks recommends sharing Azure Databricks notebooks. Notebooks can help demonstrate example use cases and visualize table properties. Your listing can include sample notebook previews that consumers can import into their workspaces.

![Notebook preview on a listing](<../../_media/sample_notebook_769dc2_2ed8e9.png>)

For more information about creating notebooks, see [Databricks notebooks](<../../20_Notebooks/notebooks.md>). If you need help creating an effective sample notebook, contact `dataproviders@databricks.com`.

Note

The **Sample notebooks** display and preview in the listings UI do not work in Chrome Incognito mode.

The following example shows how to create an effective sample notebook. It includes guidance for creating sample notebooks for your listings.

#### Marketplace starter notebook for data providers

[Get notebook](https://docs.databricks.com/notebooks/source/marketplace/marketplace-starter-notebook-for-data-providers.html)
