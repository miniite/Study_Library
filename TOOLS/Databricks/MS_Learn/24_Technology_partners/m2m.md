---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/m2m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure service principals on Azure Databricks for Power BI

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/m2m)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up an Azure Databricks service principal for machine-to-machine (M2M) OAuth authentication with Power BI, a more secure alternative to personal access tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/m2m](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set up a service principal in Azure Databricks to enable machine-to-machine (M2M) OAuth authentication with Power BI. M2M OAuth is a more secure alternative to personal access tokens for Power BI connections.

M2M OAuth provides a more secure authentication method for Power BI connections by using service principals instead of personal access tokens. This approach:

- Eliminates credential rotation concerns associated with personal access tokens.
- Provides centralized access management through service principals.
- Enhances security.

Power BI Desktop 2.143.878.0 (May 2025 release) or above is required for this authentication method.

Important

For Microsoft Entra ID managed service principal, M2M OAuth with Power BI has a 1-hour limit. Any workflow that runs longer than 1 hour fails because the Power BI connector cannot refresh the OAuth access token.

For Azure Databricks managed service principal, the connector refreshes the token automatically and this limit does not apply.

## Create a service principal and configure Azure Databricks for M2M OAuth

To set up and configure a service principal for M2M OAuth, do the following:

1. Create a service principal and assign it to a workspace. See  [Add service principals to your account](<../25_Administration/manage_service_principals/_index.md>).

   - If you choose **Microsoft Entra ID managed** as your **Management** option during setup, paste the application or client ID for the service principal.
2. Set up a client secret in Azure Databricks to generate access tokens. See  [Step 1: Create an OAuth secret](<../23_Developers/oauth_m2m/_index.md>).

   - For service principals synced from Entra, the client secret must be set in Azure Databricks. This secret is not the same secret created in Entra.
3. Grant the service principal the `SELECT` privilege on the data assets used in Power BI. See  [Grant permissions on an object](<../27_Unity_Catalog/manage_privileges/_index.md>).
4. Grant the service principal the CAN USE permission on the SQL warehouse used to connect to Power BI. See [Manage a SQL warehouse](<../18_Compute/create/_index.md>).

## Additional resources

- [Connect Power BI Desktop to Azure Databricks](<desktop/_index.md>)
- [Publish to the Power BI service from Azure Databricks](<service/_index.md>)
