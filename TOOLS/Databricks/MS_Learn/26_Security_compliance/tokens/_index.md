---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tokens"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and revoke personal access tokens

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage access authentication for Azure Databricks REST API clients using personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To authenticate to the Azure Databricks [REST API](https://docs.databricks.com/api/workspace), a user can create a personal access token (PAT) and use it in their REST API request. A user can also create a service principal and use it with a personal access token to call Azure Databricks REST APIs in their CI/CD tools and automation. This article explains how Azure Databricks admins can manage personal access tokens in their workspace. To create a personal access token, see [Authenticate with Azure Databricks personal access tokens (legacy)](<../../23_Developers/pat/_index.md>).

## Sections (read in order)

1. [Use OAuth instead of personal access tokens](<01_Use_OAuth_instead_of_personal_acce.md>)
2. [Enable or disable personal access token authentication for the workspace](<02_Enable_or_disable_personal_access.md>)
3. [Set the maximum lifetime of new personal access tokens](<03_Set_the_maximum_lifetime_of_new_pe.md>)
4. [Monitor and revoke tokens in your workspace](<04_Monitor_and_revoke_tokens_in_your.md>)
5. [Review token auto-scoping status](<05_Review_token_auto_scoping_status.md>)
