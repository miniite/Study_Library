---
id: "TOOLS/Databricks/MS_Learn/23_Developers/get_access_tokens_from_git_provider"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Git provider to Databricks

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Git credentials and connect Azure Databricks to a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to configure a user's Git credentials in Azure Databricks so you can connect remote repositories using Git folders. Choose your Git provider below and follow the authentication steps.

- [GitHub](#github)
- [GitLab](#gitlab)
- [Azure DevOps Services](#azure-devops-services)
- [Bitbucket](#bitbucket)
- [Other Git providers](#other-git-providers)

Note

You can also configure Git credentials for a service principal. Service principals are the recommended choice for jobs, CI/CD pipelines, and other automated workflows that shouldn't be associated with a user.

To authorize a service principal to access your workspace's Git folders, see [Authorize a service principal to access Git folders](<../automate_with_sp.md>).

## Sections (read in order)

1. [GitHub](<01_GitHub.md>)
2. [GitLab](<02_GitLab.md>)
3. [Azure DevOps Services](<03_Azure_DevOps_Services.md>)
4. [Bitbucket](<04_Bitbucket.md>)
