---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/data_security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/data-security"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to security partners using Partner Connect

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/data-security)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect your Azure Databricks workspace to security partner solutions using Partner Connect, which provisions the required SQL warehouse, service principal, and token.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/data-security](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/data-security); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To connect your Azure Databricks workspace to a security partner solution using Partner Connect, you typically follow the steps in this article.

Important

Before you follow the steps in this article, see the appropriate partner article for important partner-specific information. There might be differences in the connection steps between partner solutions. For example, some partner solutions allow you to connect Databricks SQL warehouses (formerly Databricks SQL endpoints) or Azure Databricks clusters, but not both.

## Requirements

See the [requirements](<partner_connect.md#requirements>) for using Partner Connect.

Important

For partner-specific requirements, see the appropriate partner article.

## Steps to connect to a security partner

To connect your Azure Databricks workspace to a security partner solution, do the following:

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the partner tile.

   If the partner tile has a check mark icon, a workspace admin has already used Partner Connect to connect your workspace to the partner. Click **Sign in** to sign in to your existing partner account and skip the rest of the steps in this section.
4. Select a catalog from the drop-down list.

   Note

   If a partner doesn't support Unity Catalog with Partner Connect, the default catalog for your Unity Catalog enabled workspace is used. If your workspace isn't Unity Catalog enabled, the legacy Hive metastore (`hive_metastore`) is used.
5. Click **Next**.

   Partner Connect creates the following resources in your workspace:

   - An Azure Databricks service principal named **`<PARTNER>_USER`**.
   - An Azure Databricks personal access token that is associated with the **`<PARTNER>_USER`** service principal.
   - A SQL warehouse named **`<PARTNER>_WAREHOUSE`** by default. You can click **Edit** to change the SQL warehouse name before you click **Next**.

   Partner Connect also grants the following privileges to the **`<PARTNER>_USER`** service principal:

   - (Unity Catalog)`USE CATALOG`: Required to interact with objects within the selected catalog.
   - (Unity Catalog)`CREATE SCHEMA`: Required to create schemas in the selected catalog.
   - (Legacy Hive metastore) `USAGE`: Required to grant the `CREATE` privilege for the catalog you selected.
   - (Legacy Hive metastore) `CREATE`: Grants the ability to create schemas in the Hive metastore.
   - **CAN USE** Grants permissions to use the SQL warehouse that Azure Databricks created on your behalf.
6. Click **Next**.
7. Click **Connect to `<Partner>`**.

   A new tab that displays the partner website opens in your web browser.
8. Complete the on-screen instructions on the partner website to create your trial partner account.
