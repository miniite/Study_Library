---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_listing/03_Create_a_listing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Marketplace listing - Create a listing

[← Share data products from storage behind a firewall](<02_Share_data_products_from_storage_b.md>) · [Fill out listing fields and options →](<04_Fill_out_listing_fields_and_option.md>) · section 3/5 of [Create a Marketplace listing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to create shares and Databricks Marketplace listings for your data products, including datasets, MCP server, and Git repository listings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing](https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Marketplace listings enable consumers to browse, select, and access your data products. All dataset listings are automatically shareable with both consumers on Azure Databricks workspaces and consumers on third-party platforms like Power BI, pandas, and Apache Spark.

Note

Some data assets, like Unity Catalog volumes, can only be shared with consumers who have access to a Unity Catalog-enabled Azure Databricks workspace. Tables, however, are shareable with all consumers. If you include both tables and volumes in a share, consumers who don't have access to a Unity Catalog-enabled workspace can only access the tabular data.

**Permissions required:** [Marketplace admin role](<../become_provider/_index.md>). If you are creating and managing personalized listings (those that require provider approval before they're fulfilled), you must also have the `CREATE RECIPIENT` and `USE RECIPIENT` privileges. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

To create a listing:

1. Log in to your Azure Databricks workspace.
2. In the sidebar, click ![Marketplace icon](<../../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. In the upper-right corner of the Marketplace page, click **Provider console**.
4. On the **Provider console** page **Listings** tab, click **Create listing**.
5. On the **New listing** page, enter your listing information. Each page in the listing wizard is described in [Fill out listing fields and options](#listing-fields-and-options).
