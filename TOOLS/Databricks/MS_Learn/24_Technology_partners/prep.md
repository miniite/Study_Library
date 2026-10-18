---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/prep"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/prep"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to data prep partners using Partner Connect

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/prep)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect your Azure Databricks workspace to data preparation and transformation partner solutions using Partner Connect, which provisions the required SQL warehouse, service principal, and token.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/prep](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/prep); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To connect your Azure Databricks workspace to a data preparation and transformation partner solution using Partner Connect, you typically follow the steps in this article.

Important

Before you follow the steps in this article, see the appropriate partner article for important partner-specific information. There might be differences in the connection steps between partner solutions. Some partner solutions also allow you to integrate with Databricks SQL warehouses (formerly Databricks SQL endpoints) or Azure Databricks clusters, but not both.

## Requirements

See the [requirements](<partner_connect.md#requirements>) for using Partner Connect.

Important

For partner-specific requirements, see the appropriate partner article.

## Steps to connect to a data preparation and transformation partner

To connect your Azure Databricks workspace to a data preparation and transformation partner solution, follow the steps in this section.

Tip

If you have an existing partner account, Databricks recommends that you follow the steps to connect to the partner solution manually in the appropriate partner article. This is because the connection experience in Partner Connect is optimized for new partner accounts.

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the partner tile.

   Note

   If the partner tile has a check mark icon inside it, an administrator has already used Partner Connect to connect the partner to your workspace. Skip to step 5. The partner uses the email address for your Azure Databricks account to prompt you to sign in to your existing partner account.
4. Select a catalog for the partner to write to, then click **Next**.

   Note

   If a partner doesn't support Unity Catalog with Partner Connect, the workspace default catalog is used. If your workspace isn't Unity Catalog-enabled, `hive_metastore` is used.

   Partner Connect creates the following resources in your workspace:

   - An Azure Databricks [service principal](<../25_Administration/service_principals.md>) named **`<PARTNER>_USER`**.
   - An Azure Databricks [personal access token](<../25_Administration/service_principals.md>) that is associated with the **`<PARTNER>_USER`** service principal.
5. Click **Next**.

   The **Email** box displays the email address for your Azure Databricks account. The partner uses this email address to prompt you to either create a new partner account or sign in to your existing partner account.
6. Click **Connect to `<Partner>`** or **Sign in**.

   A new tab opens in your web browser, which displays the partner website.
7. Complete the on-screen instructions on the partner website to create your trial partner account or sign in to your existing partner account.
