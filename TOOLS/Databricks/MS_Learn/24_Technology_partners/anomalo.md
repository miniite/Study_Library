---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/anomalo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/anomalo"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Anomalo

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/anomalo)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Anomalo to ensure accurate, complete, and consistent data that is in line with your expectations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/anomalo](https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/anomalo); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Anomalo is a data quality validation platform that ensures accurate, complete, and consistent data that is in line with your expectations. By connecting to Azure Databricks, Anomalo brings a unifying layer that ensures you can trust the quality of your data before it is consumed by various business intelligence and analytics tools or modeling and machine learning frameworks.

You can integrate your Azure Databricks clusters and Databricks SQL warehouses (formerly Databricks SQL endpoints) with Anomalo.

## Connect to Anomalo using Partner Connect

To connect your Azure Databricks workspace to Anomalo using Partner Connect, see [Connect to data governance partners using Partner Connect](<data_governance.md>).

Note

Partner Connect only supports Databricks SQL warehouses for Anomalo. To connect a cluster in your Azure Databricks workspace to Anomalo, connect to Anomalo manually.

## Connect to Anomalo manually

This section describes how to connect an existing SQL warehouse or cluster to Anomalo manually.

### Requirements

Before you connect to Anomalo manually, you must have the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Anomalo manually, do the following:

1. [Sign up](https://app.anomalo.com/signup?next=/dashboard/home) for a new Anomalo account, or [sign in](https://app.anomalo.com/login?next=/dashboard/home) to your existing Anomalo account.
2. In the sidebar of your Anomalo home page, click the **Support** icon, then click **Anomalo Documentation**.
3. Follow the steps in the article titled *Connecting your data*.

## Next steps

- Visit the [Anomalo website](https://www.anomalo.com/).
- To learn more about how to use Anomalo, click the **Support** icon in the sidebar of your Anomalo home page, then click **Anomalo Documentation**.
- For additional help, [email Anomalo support](mailto:support@anomalo.com).
