---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_proxy/01_About_Git_server_proxy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up private Git connectivity for Azure Databricks Git folders - About Git server proxy

[← overview](<_index.md>) · [How Git server proxy works →](<02_How_Git_server_proxy_works.md>) · section 1/5 of [Set up private Git connectivity for Azure Databricks Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about the Databricks Git server proxy for Git folders and how to configure your private Git repository to work with it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Git server proxy for Git folders lets you proxy Git commands from your Azure Databricks workspace to a private Git server that isn't accessible on the internet.

[Databricks Git folders](<../repos.md>) represent your connected Git repositories as folders. The contents of these folders are version-controlled by syncing to the connected Git repository. By default, Git folders can only synchronize with repositories accessible on the internet. If you host a private Git server or your Git server is behind a firewall, you must use Git server proxy with Git folders. Your Git server must be accessible from your Azure Databricks compute plane.

### When to use Git server proxy

Use the following guidance to determine whether you need to set up Git server proxy:

- You need Git server proxy if your Git server is private, on-premises, or behind a firewall, such as GitHub Enterprise Server, Bitbucket Server, GitLab self-managed, or Azure DevOps Server.
- You don't need Git server proxy if your repositories are on cloud-hosted services accessible from the public internet, such as GitHub.com, GitLab.com, Bitbucket Cloud, or Azure DevOps Services.

Once enabled, all Git folders traffic in your workspace routes through the proxy cluster, including public repositories.
