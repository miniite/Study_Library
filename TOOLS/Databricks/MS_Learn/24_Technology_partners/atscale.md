---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/atscale"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/atscale"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to AtScale

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/atscale)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to connect your Azure Databricks workspace to AtScale. AtScale's semantic layer makes lakehouse data easily consumable by BI tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/atscale](https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/atscale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AtScale's semantic layer delivers a single source of governed metrics and KPIs, tied to live lakehouse data and to BI tools including Excel, Tableau, and Power BI.

You can connect Databricks SQL warehouses (formerly Databricks SQL endpoints) and Azure Databricks clusters to AtScale.

## Connect to AtScale using Partner Connect

Note

Partner Connect only supports SQL warehouses for AtScale connections.

To connect to AtScale using Partner Connect, see [Connect to semantic layer partners using Partner Connect](<semantic_layer.md>).

## Connect to AtScale manually

This section describes how to connect to AtScale manually.

Note

To connect to AtScale faster, use Partner Connect. Partner Connect only supports SQL warehouses for AtScale connections.

### Requirements

Before you connect to AtScale manually, you must have the following:

- An AtScale account.

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Manual connection steps

To connect to AtScale manually, see [Adding Databricks Data Warehouses](https://www.atscale.com/wp-content/uploads/2022/11/AtScale-Databricks-Documentation.pdf) on the AtScale website.

## Next steps

Read the AtScale documentation:

1. Log in to your AtScale account.
2. Click the **Help** icon.
3. Click **Documentation**.

## Additional resources

- [AtScale website](https://www.atscale.com/)
- [Services and support](https://www.atscale.com/services-support/)
