---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_proxy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up private Git connectivity for Azure Databricks Git folders

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the Databricks Git server proxy for Git folders and how to configure your private Git repository to work with it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you host a private Git server (such as GitHub Enterprise Server, Bitbucket Server, or GitLab self-managed) or your Git server is behind a firewall, you can use the Git server proxy to connect Databricks Git folders to your private repositories. The proxy routes Git commands from your Azure Databricks workspace through a compute resource to your private Git server.

## Sections (read in order)

1. [About Git server proxy](<01_About_Git_server_proxy.md>)
2. [How Git server proxy works](<02_How_Git_server_proxy_works.md>)
3. [Set up Git Server Proxy](<03_Set_up_Git_Server_Proxy.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
5. [Frequently asked questions](<05_Frequently_asked_questions.md>)
