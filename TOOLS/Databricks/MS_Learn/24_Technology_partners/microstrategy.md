---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/microstrategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/microstrategy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to MicroStrategy

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/microstrategy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to MicroStrategy so you can make data-driven decisions and optimize business processes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/microstrategy](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/microstrategy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to use MicroStrategy Workstation with an Azure Databricks cluster or a Databricks SQL warehouse (formerly Databricks SQL endpoint).

## Requirements

Before you connect to MicroStrategy manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Connect to MicroStrategy manually

To connect to MicroStrategy manually, do the following:

1. Start MicroStrategy Workstation.
2. In the navigation bar, in the **Analysis** area, next to **Dossiers**, click the plus (**Create a new dossier**) icon.
3. In the **Untitled Dossier** window, in the **Datasets** panel, click **New Data**. If the **Datasets** pane is not visible, in the navigation bar, click the dataset (**Click to Open Datasets Panel**) icon.
4. In the **Data Sources** dialog, click the **Databricks** icon. If the **Databricks** icon is not visible, scroll to view it, or in the **Search** box, enter **Databricks**.
5. In the **Select Import Options**, click to **Select Tables**, **Build a Query**, or **Type a Query**, and click **Next**.
6. In the **Import from Table - Select** or **Import from Table - SQL Editor** dialog, next to **Data Sources**, click the plus (**New Data Source**) icon.
7. In the **Connections** dialog, enter a **Connection Name**.
8. For **[JDBC URL]**, enter the JDBC URL from Step 1. If the URL ends with `;UID=token;PWD=<personal-access-token>`, do not include that portion of the URL, as you will provide this information next.
9. If a **Token** box displays, enter your personal access token from Step 1.
10. If a **User** box displays, enter the word `token`.
11. If a **Password** box displays, enter your personal access token from Step 1.
12. Click **Save**.

## Additional resources

To continue using MicroStrategy Workstation, see the following resources on the MicroStrategy website:

- [Introduction to Dossiers](https://www2.microstrategy.com/producthelp/Current/Workstation/en-us/Content/Intro_to_Dossiers.htm)
- [How to Connect to Databricks](https://www2.microstrategy.com/producthelp/Current/Gateway_Connections/WebHelp/Lang_1033/Content/databricks.htm)
- [MicroStrategy Workstation Help](https://www2.microstrategy.com/producthelp/current/workstation/en-us/content/home_workstation.htm)

[Support](https://www.microstrategy.com/support)
