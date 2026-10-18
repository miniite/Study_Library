---
id: "TOOLS/Databricks/MS_Learn/23_Developers/get_access_tokens_from_git_provider/02_GitLab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Git provider to Databricks - GitLab

[← GitHub](<01_GitHub.md>) · [Azure DevOps Services →](<03_Azure_DevOps_Services.md>) · section 2/4 of [Connect your Git provider to Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure Git credentials and connect Azure Databricks to a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These instructions apply to both GitLab.com and GitLab Self-Managed (formerly GitLab Enterprise Edition).

To create a personal access token in GitLab:

1. Click your user icon and select **Preferences**.
2. Click **Personal access tokens** in the sidebar.
3. Click **Add new token**.
4. Enter a name for the token.
5. Select the scopes for your desired permission levels. See [Personal access token scopes](https://gitlab.com/help/user/profile/personal_access_tokens#personal-access-token-scopes) in the GitLab documentation.
6. Click **Create token**.
7. Copy the token and enter it in Azure Databricks under **Settings** > **Linked accounts**.

For fine-grained access to a specific project, use [project access tokens](https://docs.gitlab.com/ee/user/project/settings/project_access_tokens.html).
