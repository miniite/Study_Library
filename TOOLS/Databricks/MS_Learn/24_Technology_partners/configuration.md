---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/configuration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks sign-on from partner solutions

**Learn page** · `partner-tools` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/configuration)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover configurations that enable Azure Databricks sign-on from partner solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/configuration](https://learn.microsoft.com/en-us/azure/databricks/integrations/configuration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports integrations with your favorite BI tools, including Power BI and Tableau. Some of these partner applications are enabled in your account by default as **published OAuth application integrations**. OAuth application integrations allow users to access Azure Databricks from partner applications using single sign-on (SSO). Account admins can disable published partner OAuth applications for their account. See [Disable dbt Core, Power BI, Tableau Desktop, or Tableau Cloud OAuth application using the CLI](<enable_disable_oauth.md#disable-oauth-published-app>).

Published partner OAuth applications include dbt Core, Power BI, Tableau Desktop, and Tableau Cloud. Some other partner OAuth applications (for example, Tableau Server) require additional configuration and must be manually enabled as **custom OAuth application integrations** by an account admin.

- For generic custom OAuth application creation steps (CLI), see [Enable custom OAuth applications using the CLI](<enable_disable_oauth.md#enable-custom-app-cli>).
- For generic custom OAuth application creation steps (UI), see [Enable custom OAuth applications using the Azure Databricks UI](<enable_disable_oauth.md#enable-custom-app-ui>).
- For custom OAuth application creation steps (CLI) that are specific to Tableau Server, see [Configure Azure Databricks sign-on from Tableau Server](<configure_oauth_tableau.md>).

Note

Enabling, disabling, or updating an OAuth application can take 30 minutes to process.

## In this section

- [Configure Azure Databricks sign-on from Tableau Server](<configure_oauth_tableau.md>)
- [Enable or disable partner OAuth applications](<enable_disable_oauth.md>)
- [Override partner OAuth token lifetime policy](<manage_oauth.md>)
- [Configure Azure Databricks sign-on from dbt Core with Microsoft Entra ID](<configure_oauth_dbt.md>)
