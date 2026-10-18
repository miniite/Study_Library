---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/get_started_consumer/05_Access_the_shared_data_using_Unity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces) - Access the shared data using Unity Catalog

[← Request access to data products in the Marketplace](<04_Request_access_to_data_products_in.md>) · [View sample notebooks →](<06_View_sample_notebooks.md>) · section 5/8 of [Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to access data products in Databricks Marketplace. This article is intended for data consumers on Databricks workspaces that are enabled for Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Access to the data in your Azure Databricks workspace depends on the data product type:

- Marketplace datasets and models are shared with you in a read-only catalog in Azure Databricks. Catalogs are the top-level container for data assets that are managed by Unity Catalog. For more information about the data object hierarchy in Unity Catalog, see [Database objects in Azure Databricks](<../../06_Data_guides/database_objects.md>).

  Once the provider has shared the data with you, you have a few ways of accessing the catalog. The sections that follow describe some of these access options.
- Notebooks are shared directly in the Marketplace listing, and you can import them from the listing into your workspace.

### Access shared datasets in the Marketplace

To access shared data from the Marketplace:

1. In the sidebar, click ![Marketplace icon](<../../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. On the Marketplace landing page, click **My requests** in the upper right-hand corner.
3. On the **Installed data products** tab, find the data product, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the end of the data product row, and select **View data**.

   You can also click the data product name to open the data product details page, where you can click the **Open** button to view the data.

   Catalog Explorer opens to the catalog that contains the data set, where you can access the data or manage access for other team members. See [Grant access to other team members](#grant-access).

   To learn more about accessing shared data in Azure Databricks, see [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).

### Access shared datasets in Catalog Explorer

To access shared data directly from Catalog Explorer:

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. If you know the name of the catalog that holds the shared data, search for it and select it.

If you don't know the catalog name but you do know the provider name, you can find the catalog in Catalog Explorer by doing the following:

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. In the left pane of Catalog Explorer, click **OpenSharing** and then **Shared with me**.
3. On the **Providers** tab, click the provider name.
4. On the **Shares** tab, find the catalog name and click it to open it.

### Access shared datasets using the Databricks CLI or SQL statements

You can also find and access the catalog that contains the shared data using the Databricks CLI or SQL statements in an Azure Databricks notebook or Databricks SQL editor query. For details, see [Access data in a shared table or volume](<../read_data_databricks/_index.md>). You can skip the sections that describe how to create a catalog, since Databricks Marketplace does this for you.

## Grant access to other team members

If you are the user who requested the shared data, you are the owner of the catalog that contains that data in your workspace. As such, you can grant your team members access to the catalog and refine access at the schema, table, view, row, and column level, just as you do any data in Unity Catalog. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>). That said, table and view data under a shared catalog is read-only, which means that you can only grant your team read operations like `DESCRIBE`, `SHOW`, and `SELECT`.

You can also transfer ownership of the catalog or the objects inside it.
