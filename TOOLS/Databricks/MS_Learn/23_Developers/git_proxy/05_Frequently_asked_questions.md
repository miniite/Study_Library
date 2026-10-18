---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_proxy/05_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up private Git connectivity for Azure Databricks Git folders - Frequently asked questions

[← Troubleshooting](<04_Troubleshooting.md>) · [overview ↑](<_index.md>) · section 5/5 of [Set up private Git connectivity for Azure Databricks Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about the Databricks Git server proxy for Git folders and how to configure your private Git repository to work with it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are common questions about Git server proxy configuration and usage.

**How do I check if the Git proxy is running?**

Import and run the [Git proxy debug notebook](https://github.com/databricks/databricks-repos-proxy/blob/main/debug_git_proxy_jupyter.ipynb). The results show if there are issues with the Git proxy service.

**Can workspaces share proxy clusters?**

Each Azure Databricks workspace requires its own proxy cluster. You can't share a proxy cluster across multiple workspaces, and each workspace can have only one Git proxy server cluster.

**Can I route only some Git traffic through the proxy?**

All Databricks Git folders-related traffic routes through the proxy cluster, even for public Git repositories. Your Azure Databricks workspace doesn't differentiate between proxied and non-proxied repositories.

**Which Git providers are supported?**

Databricks Git folders support GitHub Enterprise, Bitbucket Server, Azure DevOps Server, and GitLab self-managed. Other enterprise Git server providers should also work if they conform to common Git specifications.

**Is GNU Privacy Guard (GPG) commit signing supported?**

No.

**Is SSH transport supported?**

No. Only HTTPS is supported.

**Can I use a non-default HTTPS port?**

The enablement notebook assumes your Git server uses the default HTTPS port 443. Set the environment variable `GIT_PROXY_CUSTOM_HTTP_PORT` to use a different port.

**Do users need to change Git URLs for the proxy?**

No. Users enter the normal Git repository URL, such as `https://git.company.com/org/repo-name.git`. All Git traffic for Databricks Git folders routes through the proxy transparently.

**How does authentication work with the proxy?**

The proxy uses the user's Git credential to authenticate to the Git server. Access is restricted by the permissions specified in that credential.
