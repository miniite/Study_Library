---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/rivery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/rivery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Rivery

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/rivery)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with Rivery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/rivery](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/rivery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rivery helps you ingest, orchestrate, and take action on all of your data. Rivery empowers organizations to support more data sources, larger and more complex datasets, accelerate time to insights, and increase access to data across the entire organization.

You can integrate your Databricks SQL warehouses (formerly Databricks SQL endpoints) with Rivery.

Note

Rivery does not integrate with Azure Databricks clusters.

## Connect to Rivery using Partner Connect

To connect to Rivery using Partner Connect, do the following:

1. [Connect to ingestion partners using Partner Connect](<ingestion.md>).
2. In your Rivery account, choose **Connections**. The connection to your SQL warehouse should be displayed.

   If the connection is not displayed, you can troubleshoot by skipping ahead to connect to Rivery manually.

## Connect to Rivery manually

Use the following instructions to manually connect Rivery to a SQL warehouse in your workspace.

Note

To connect your SQL warehouses faster to Rivery, use Partner Connect.

### Requirements

Before you connect to Rivery manually, you need the following:

- An Azure Databricks [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).
- A SQL warehouse.

  - To create a SQL warehouse in your workspace, see [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- Connection details for your SQL warehouse. See [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details). Specifically, you need the SQL warehouse's **Server Hostname**, **Port**, and **HTTP Path** field values.

### Steps to connect

To connect to Rivery manually, follow the steps in this section.

Tip

If the **Rivery** tile in Partner Connect has a check mark icon inside of it, you can get the connection details for the connected SQL warehouse by clicking the tile and then expanding **Connection details**. Note however that the **Personal access token** here is hidden; you must [create a replacement personal access token](<partner_connect.md#how-to-create-token>) and enter that new token instead when Rivery asks you for it.

1. Sign in to your Rivery account, or create a new Rivery account, at <https://console.rivery.io>.
2. Click **Connections**.

   Important

   If you sign in to your organization's Rivery account, there might already be a list of existing connection entries with the Databricks logo. *These entries might contain connection details for SQL warehouses in workspaces that are separate from yours.* If you still want to reuse one of these connections, and you trust the SQL warehouse and have access to it, choose that destination and skip the remaining steps in this section.
3. Click **Create New Connection**.
4. Choose **Databricks**. Use the **Filter Data Sources** box to find it if necessary.
5. Enter a **Connection Name** and an optional **Description**.
6. Enter the **Server Hostname**, **Port**, and **HTTP Path** from the connection details for your SQL warehouse.
7. Enter your token in **Personal Access Token**.
8. Click **Save**.
9. Click the lightning bolt (**Test connection**) icon.

## Additional resources

See the following resources on the [Rivery website](https://rivery.io):

- [Data Source to Target Overview](https://docs.rivery.io/docs/data-source-to-target-overview)
- [Documentation](https://docs.rivery.io/docs/start-here)
- [Community](https://community.rivery.io/)
- [Support](https://docs.rivery.io/docs/rivery-support-overview)
