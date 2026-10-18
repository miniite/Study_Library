---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/census"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/census"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Census

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/census)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Census, a reverse ETL platform that syncs customer data from your lakehouse into downstream business tools such as Salesforce, HubSpot, and Google Ads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/census](https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/census); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Census is a reverse ETL platform that syncs customer data from you lakehouse into downstream business tools such as Salesforce, HubSpot, and Google Ads.

You can integrate your Databricks SQL warehouses and Azure Databricks clusters with Census.

## Connect to Census using Partner Connect

To connect your Azure Databricks workspace to Census using Partner Connect, see [Connect to reverse ETL partners using Partner Connect](<reverse_etl.md>).

Note

Partner Connect only supports SQL warehouses for Census. To connect a cluster to Census, connect to Census manually.

## Connect to Census manually

This section describes how to connect an existing SQL warehouse or cluster in your Azure Databricks workspace to Census manually.

Note

For Databricks SQL warehouses, you can connect to Census using Partner Connect to simplify the experience.

### Requirements

Before you connect to Census manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Census manually, follow [Databricks](https://docs.getcensus.com/sources/databricks) in the Census documentation.

## Additional resources

Explore the following Census resources:

- [Website](https://www.getcensus.com/)
- [Documentation](https://docs.getcensus.com/)
- [Support](mailto:support@getcensus.com)
