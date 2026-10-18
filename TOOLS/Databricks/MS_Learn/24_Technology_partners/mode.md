---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Mode

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/mode)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Mode, which provides a unified, horizontal analytics layer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/mode](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to use Mode with an Azure Databricks cluster or a Databricks SQL warehouse (formerly Databricks SQL endpoint).

## Requirements

Before you connect to Mode manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Connect to Mode manually

To connect to Mode manually, do the following:

1. [Sign in to Mode](https://app.mode.com/).
2. Click **Definitions > Data > Manage Connections > Connect a database**.
3. In the list labelled **Or choose from a list of databases we support**, choose **Databricks**.
4. On the **Enter your Databricks credentials** page, enter the following information:
   1. For **Host**, enter the **Server Hostname** value from the requirements.
   2. For **Port**, enter the **Port** value from the requirements.
   3. For **Database name**, enter the name of the database that you want to use.
   4. For **Token**, enter the personal access token from the requirements.
   5. For **HTTP Path**, enter the **HTTP Path** value from the requirements.
5. Click **Connect**.

## Additional resources

To continue using Mode, see the following resources on the Mode website:

- [Quick reference guide](https://mode.com/help/articles/quick-reference-guide/)
- [Getting started with Mode](https://mode.com/help/articles/getting-started-with-mode/)
- [Connect your database](https://mode.com/help/connect-your-database)
- [Navigate and organize content](https://mode.com/help/navigate-and-organize-content)
- [Query and analyze data](https://mode.com/help/query-and-analyze-data)
- [Visualize and present data](https://mode.com/help/visualize-and-present-data)
- [Explore and share data](https://mode.com/help/explore-and-share-data)
- [Mode Help](https://mode.com/help/)
- [Contact Mode](https://mode.com/help/articles/contact-us/)
