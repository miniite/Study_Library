---
id: "TOOLS/Databricks/MS_Learn/23_Developers/get_access_tokens_from_git_provider/04_Bitbucket"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Git provider to Databricks - Bitbucket

[← Azure DevOps Services](<03_Azure_DevOps_Services.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect your Git provider to Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure Git credentials and connect Azure Databricks to a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports both Bitbucket Cloud and Bitbucket Data Center (formerly Bitbucket Server).

For **Bitbucket Cloud**, Databricks supports authentication using API tokens, access tokens, and app passwords. Databricks recommends using API tokens for users and access tokens for service principals.

For **Bitbucket Data Center**, use a personal access token with repository read and write permissions. See the [Bitbucket Data Center documentation](https://confluence.atlassian.com/bitbucketserver/personal-access-tokens-939515499.html).

### API token (recommended)

To generate a scoped Bitbucket API token, follow the [Bitbucket documentation](https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/).

The token must have `read:repository:bitbucket` and `write:repository:bitbucket` scopes.

![Select bitbucket API scopes](<../../_media/select_bitbucket_scopes_225f9b_329b63.png>)

Add the token in Azure Databricks under **Settings** > **Linked accounts**.

### Access token

Bitbucket access tokens provide scoped authentication to repositories, projects, or workspaces. They're designed for CI/CD and are recommended for service principals. To create an access token, see the [Bitbucket documentation on access tokens](https://support.atlassian.com/bitbucket-cloud/docs/access-tokens/).

To configure access tokens for a service principal, see [Authorize a service principal to access Git folders](<../automate_with_sp.md>).

### App password

Note

Atlassian is deprecating app passwords for Bitbucket, with full deprecation scheduled for June 9, 2026. After this date, app passwords won't work. Databricks recommends migrating to API tokens, which provide enhanced security and admin control. For more information, see [Bitbucket Cloud transitions to API tokens](https://www.atlassian.com/blog/bitbucket/bitbucket-cloud-transitions-to-api-tokens-enhancing-security-with-app-password-deprecation).

When adding an app password in Azure Databricks, you must enter your Bitbucket username in the **Git provider username** field under **Settings** > **Linked accounts**.

## Other Git providers

If your Git provider isn't listed, try selecting **GitHub** and entering the PAT from your provider. This approach often works but isn't guaranteed.
