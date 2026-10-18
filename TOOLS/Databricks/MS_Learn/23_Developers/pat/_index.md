---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure Databricks personal access tokens (legacy)

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks authentication by using Azure Databricks personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks personal access tokens (PATs) let you authenticate to resources and APIs at the workspace level. You can store them in environment variables or Azure Databricks [configuration profiles](<../config_profiles.md>). Each PAT is valid for only one workspace, and a user can create up to 600 PATs per workspace. Azure Databricks automatically revokes PATs that haven’t been used for 90 days.

Important

Where possible, Databricks recommends using OAuth instead of PATs for user account authentication because OAuth provides stronger security. To learn how to authenticate with a Databricks user account using OAuth, see [Authorize user access to Azure Databricks with OAuth](<../oauth_u2m/_index.md>).

You can't use personal access tokens to automate Azure Databricks [account-level](https://docs.databricks.com/api/account) functionality. Instead, use the Microsoft Entra ID tokens of Azure Databricks account admins. Azure Databricks account admins can be users or service principals. For more information, see:

- [Manage users](<../../25_Administration/users/_index.md>)
- [Service principals](<../../25_Administration/service_principals.md>)
- [Groups](<../../25_Administration/groups.md>)

## Sections (read in order)

1. [Create personal access tokens for workspace users](<01_Create_personal_access_tokens_for.md>)
2. [Create personal access tokens for service principals](<02_Create_personal_access_tokens_for.md>)
3. [Perform personal access token authentication](<03_Perform_personal_access_token_auth.md>)
4. [Use the Azure Databricks REST API to issue personal access tokens](<04_Use_the_Azure_Databricks_REST_API.md>)
