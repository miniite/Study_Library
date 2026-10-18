---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tokens/01_Use_OAuth_instead_of_personal_acce"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and revoke personal access tokens - Use OAuth instead of personal access tokens

[← overview](<_index.md>) · [Enable or disable personal access token authentication for the workspace →](<02_Enable_or_disable_personal_access.md>) · section 1/5 of [Monitor and revoke personal access tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Manage access authentication for Azure Databricks REST API clients using personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends you use OAuth access tokens instead of PATs for greater security and convenience. Databricks continues to support PATs, but due to their greater security risk, it is suggested that you audit your account's current PAT usage, and migrate your users and service principals to OAuth access tokens. To create an OAuth access token (instead of a PAT) to use with a service principal in automation, see [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

Databricks recommends you minimize your personal access token exposure with the following steps:

1. Set a short lifetime for all new tokens created in your workspaces. The lifetime should be less than 90 days. By default, the maximum lifetime for all new tokens is 730 days (two years).
2. Work with your Azure Databricks workspace administrators and users to switch to those tokens with shorter lifetimes.
3. Revoke all long-lived tokens to reduce the risk of these older tokens getting misused over time. Databricks automatically revokes all PATs for your Azure Databricks workspaces when the token hasn't been used in 90 or more days.

## Requirements

You must be an admin to manage personal access tokens.

Azure Databricks account admins can monitor and revoke personal access tokens across the account.

Azure Databricks workspace admins can do the following:

- Disable personal access tokens for a workspace.
- Control which non-admin users can create tokens and use tokens.
- Set a maximum lifetime for new tokens.
- Monitor and revoke tokens in their workspace.

Managing personal access tokens in your workspace requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

## Monitor and revoke personal access tokens in the account

Account admins can monitor and revoke personal access tokens from the account console. The queries to monitor tokens run only when an account admin uses the token report page.

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **Security** and **Token report**.

   You can filter by the token owner, workspace, created date, expiration date, and date the token was last used. Use the buttons on the top of the report to filter for access tokens for inactive principals or access tokens with no expiration date.
3. To export a report to a CSV, click **Export**.
4. To revoke a token, select a token and click **Revoke**.
