---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_proxy/02_How_Git_server_proxy_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up private Git connectivity for Azure Databricks Git folders - How Git server proxy works

[← About Git server proxy](<01_About_Git_server_proxy.md>) · [Set up Git Server Proxy →](<03_Set_up_Git_Server_Proxy.md>) · section 2/5 of [Set up private Git connectivity for Azure Databricks Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about the Databricks Git server proxy for Git folders and how to configure your private Git repository to work with it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Git server proxy for Databricks Git folders proxies Git commands from the Databricks control plane to a *proxy cluster* running in your workspace's compute plane. The proxy cluster is configured to run a proxy service that receives Git commands from the Databricks control plane and forwards them to your Git server. Proxying doesn't affect the security architecture of your Databricks control plane.

The following illustrates the overall system architecture:



Important

Databricks provides an [enablement notebook](#enablement-notebook) to configure your Git server instance to proxy commands for Databricks Git folders. [Get the enablement notebook on GitHub](https://github.com/databricks/databricks-repos-proxy/blob/main/enable_git_proxy_jupyter.ipynb). The Databricks Git server proxy is designed to work with the Databricks Runtime version included in the configuration notebook. Don't update the Databricks Runtime version of the proxy cluster.
