---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/fivetran"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/fivetran"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Fivetran

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/fivetran)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with Fivetran.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/fivetran](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/fivetran); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fivetran automated data integration adapts as schemas and APIs change, ensuring reliable data access and simplified analysis with ready-to-query schemas.

You can integrate your Databricks SQL warehouses (formerly Databricks SQL endpoints) and Azure Databricks clusters with Fivetran. The Fivetran integration with Azure Databricks helps you centralize data from disparate data sources into Delta Lake.

## Connect to Fivetran using Partner Connect

This section describes how to connect to Fivetran using Partner Connect. Each user creates their own connection.

Note

The per-user connection experience is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). You can disable the ability to create per-user connections by contacting your Azure Databricks account team.

### Before you connect using Partner Connect

Before you connect to Fivetran using Partner Connect, make sure you have the following:

- The workspace admin user role or the following permissions:
  - The [CAN USE](<../26_Security_compliance/access_control/_index.md>) permission for a SQL warehouse
  - The [CAN USE](<../26_Security_compliance/tokens/_index.md>) permission for token usage
- For data managed by Unity Catalog, the following metastore object privileges for the catalog you want Fivetran to write to:
  - `USE CATALOG` and`CREATE SCHEMA` on the catalog.
  - (Optional) To specify a destination location, **CREATE EXTERNAL TABLE** on the external location and access to data in cloud object storage.
- For data managed by the legacy Hive metastore, the following metastore object privileges for the catalog you want Fivetran to write to:
  - `USAGE` and `CREATE` on the catalog
  - (Optional) To specify a destination location, access to data in cloud object storage.

Privileges for Unity Catalog metastore objects can be granted by a metastore admin, the owner of the object, or the owner of the catalog or schema that contains the object. For more information, see [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

Privileges for legacy Hive metastore objects can be granted by a workspace admin or the owner of the object. For more information, see [Hive metastore privileges and securable objects (legacy)](<../27_Unity_Catalog/object_privileges/_index.md>).

Access to data in cloud object storage must be configured by a workspace admin with sufficient permissions in the cloud object storage account. For more information, see [Data access configurations](<../25_Administration/data_access_configuration.md>).

### Partner Connect steps

To connect your Azure Databricks workspace to Fivetran using Partner Connect, do the following:

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the **Fivetran** tile.

   The steps in this section create a user-level Fivetran trial account. To sign in to an existing workspace-level Fivetran trial account, click **Use existing connection**, complete the on-screen instructions to sign in to Fivetran, and skip the rest of the steps in this article.
4. Select a SQL warehouse. If the SQL warehouse is stopped, click **Start**.
5. If your workspace is enabled for Unity Catalog, select a catalog for Fivetran to write to, then click **Next**.

   Partner Connect generates an Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) that is associated with your user.
6. Click **Connect to Fivetran**.

   A new tab opens in your web browser that displays the Fivetran website.
7. Complete the on-screen instructions on the Fivetran website to create your trial partner account.

## Connect to Fivetran manually

For an overview of the manual connection procedure, watch this YouTube video (2 minutes).

Note

To connect a SQL warehouse with Fivetran faster, use Partner Connect.

### Before you connect manually

Before you connect to Fivetran manually, you must have the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

Tip

If the **Fivetran** tile in Partner Connect in your workspace has a check mark icon inside of it, you can get the connection details for the connected SQL warehouse by clicking the tile and then expanding **Connection details**. The **Personal access token** is hidden; you must [create a replacement personal access token](<partner_connect.md#how-to-create-token>) and enter that new token instead when Fivetran asks you for it.

### Manual steps

To connect to Fivetran manually, do the following:

1. Sign in to your Fivetran account, or create a new Fivetran account, at <https://fivetran.com/login>.

   Important

   If you sign in to your organization's Fivetran account, a **Choose Destination** page may display, listing one or more existing destination entries with the Databricks logo. *These entries might contain connection details for compute resources in workspaces that are separate from yours.* If you still want to reuse one of these connections, and you trust the compute resource and have access to it, choose that destination and then skip ahead to next steps. Otherwise, choose any available destination to get past this page.
2. In your **Dashboard** page in Fivetran, click the **Destinations** tab.
3. Click **Add Destination**.
4. Enter a **Destination name** and click **Add**.
5. On the **Fivetran is modern ELT** page, click **Set up a connector**.
6. Click a data source, and then click **Next**.
7. Follow the on-screen instructions in the **Setup Guide** in Fivetran to finish setting up the connector.
8. Click **Save & Test**.
9. After the test succeeds, click **Continue**.
10. On the **Select your data's destination** page, click **Databricks on Azure**.
11. Click **Continue Setup**.
12. Complete the on-screen instructions in Fivetran to enter the connection details for your existing Azure Databricks compute resource, specifically the **Server Hostname** and **HTTP Path** field values, and the token that you generated earlier.
13. Click **Save & Test**.
14. After the test succeeeds, click **Continue**.
15. Continue to next steps.

## Additional resources

Explore one or more of the following resources on the Fivetran website:

- [Getting Started](https://fivetran.com/docs/getting-started)
- [Architecture](https://fivetran.com/docs/getting-started/architecture)
- [Connectors](https://fivetran.com/docs/getting-started/fivetran-dashboard/connectors)
- [Destinations](https://fivetran.com/docs/getting-started/fivetran-dashboard/destination)
- [Sync Overview](https://fivetran.com/docs/getting-started/syncoverview)
- [Transformations](https://fivetran.com/docs/transformations)
- [Fivetran Documentation](https://fivetran.com/docs)
- [Fivetran Support](https://support.fivetran.com/hc)
