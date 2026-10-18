---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dataiku"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ml/dataiku"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Dataiku

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/dataiku)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Dataiku, an end-to-end AI platform for data preparation, AutoML, and MLOps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ml/dataiku](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/dataiku); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dataiku is an end-to-end AI platform for data preparation, AutoML, and MLOps. You can integrate your Databricks SQL warehouses and Azure Databricks clusters with Dataiku.

## Connect to Dataiku using Partner Connect

Note

Partner Connect only supports SQL warehouses for Dataiku. To connect a cluster to Dataiku, connect to Dataiku manually.

To connect your Azure Databricks workspace to Dataiku using Partner Connect, do the following:

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the partner tile.

   Note

   If the Dataiku tile has a check mark icon inside it, an administrator has already used Partner Connect to connect Dataiku to your workspace. Skip to step 5. The partner uses the email address for your Azure Databricks account to prompt you to sign in to your existing Dataiku account.
4. Select a catalog from the drop-down list, and then click **Next**.

   Note

   If your workspace is Unity Catalog-enabled, but the partner doesn't support Unity Catalog with Partner Connect, the workspace default catalog is used. If your workspace isn't Unity Catalog-enabled, `hive_metastore` is used.
5. Select a schema from the drop-down list, and then click **Add**. You can repeat this step to add multiple schemas.
6. Click **Next**.

   Partner Connect creates the following resources in your workspace:

   - An Azure Databricks [service principal](<../25_Administration/service_principals.md>) named **`<PARTNER>_USER`**.
   - An Azure Databricks [personal access token](<../25_Administration/service_principals.md>) that is associated with the **`<PARTNER>_USER`** service principal.

   Partner Connect also grants the following privileges to the **`<PARTNER>_USER`** service principal:

   - (Unity Catalog)`USE CATALOG`: Required to interact with objects within the selected catalog.
   - (Unity Catalog) `USE SCHEMA`: Grants the ability to read the schemas you selected.
   - (Unity Catalog)`CREATE SCHEMA`: Grants the ability to create schemas in the selected catalog.
   - (Legacy Hive metastore) `USAGE`: Required to interact with objects within `hive_metastore` and the selected schemas.
   - (Legacy Hive metastore) `CREATE`: Grants the ability to create a schema in `hive_metastore`.
   - (Legacy Hive metastore) **READ\_METADATA**: Grants the ability to read metadata for the schemas you selected.
   - (Legacy Hive metastore) **SELECT**: Grants the ability to read the schemas you selected.
7. Click **Next**.

   The **Email** box displays the email address for your Azure Databricks account. Dataiku uses this email address to prompt you to either create a new partner account or sign in to your existing partner account.
8. Click **Connect to Dataiku** or **Sign in**.

   A new tab opens in your web browser, which displays the Dataiku website.
9. Complete the on-screen instructions on the Dataiku website to create your trial Dataiku account or sign in to your existing Dataiku account.

## Connect to Dataiku manually

This section describes how to connect an existing SQL warehouse or cluster in your Azure Databricks workspace to Dataiku manually.

Note

For Databricks SQL warehouses, you can connect to Dataiku using Partner Connect to simplify the experience.

### Requirements

Before you connect to Dataiku manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Dataiku manually, follow [Databricks](https://doc.dataiku.com/dss/latest/connecting/sql/databricks.html) in the Dataiku documentation.

## Additional resources

Explore the following Dataiku resources:

- [Website](https://www.dataiku.com/)
- [Documentation](https://doc.dataiku.com/dss/latest/)
- [Support](https://support.dataiku.com/support/home)
