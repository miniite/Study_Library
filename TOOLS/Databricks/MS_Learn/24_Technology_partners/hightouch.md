---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/hightouch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/hightouch"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Hightouch

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/hightouch)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Hightouch, a reverse ETL platform that syncs data from Databricks into business tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/hightouch](https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/hightouch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hightouch syncs your data in Azure Databricks to the tools that your business teams rely on.

You can integrate your Databricks SQL warehouses (formerly Databricks SQL endpoints) and Azure Databricks clusters with Hightouch.

## Connect to Hightouch using Partner Connect

To connect your Azure Databricks workspace to Hightouch using Partner Connect, see [Connect to reverse ETL partners using Partner Connect](<reverse_etl.md>).

Note

Partner Connect only supports SQL warehouses for Hightouch. To connect a cluster to Hightouch, connect to Hightouch manually.

## Connect to Hightouch manually

This section describes how to connect an existing SQL warehouse or cluster in your Azure Databricks workspace to Hightouch manually.

Note

For Databricks SQL warehouses, you can connect to Hightouch using Partner Connect to simplify the experience.

### Requirements

Before you connect to Hightouch manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Hightouch manually, do the following:

1. [Sign up](https://app.hightouch.com/signup) for a new Hightouch account, or [sign in](https://app.hightouch.com/login) to your existing Hightouch account.
2. Create a workspace by clicking **Create a workspace**, or select an existing workspace.
3. If you chose to create a workspace, enter a name for the workspace, and then click **Create workspace**.
4. In the workspace navigation pane, click **Sources**.
5. Click **Add source**.
6. Click **Databricks**, and then click **Continue**.
7. For **Server Hostname**, enter the **Server Hostname** value from the requirements.
8. For **Port**, enter the **Port** value from the requirements.
9. For **HTTP Path**, enter the **HTTP Path** value from the requirements.
10. For **Access Token**, enter the token value from the requirements.
11. For **Default Schema**, enter the name of the target database within the workspace.
12. Click **Test Connection**.
13. After the connection attempt succeeds, click **Continue**.
14. Enter a name for the connection, and then click **Finish**.

## Next steps

Create a destination, a model, and a sync. See [Create your first sync](https://hightouch.com/docs/syncs/create-your-first-sync) in the Hightouch documentation.

## Additional resources

- [Hightouch website](https://www.hightouch.com)
- [Hightouch documentation](https://hightouch.com/docs/)
- [Databricks connection details](https://hightouch.com/docs/sources/databricks/)
- [Hightouch support](mailto:hello@hightouch.com)
