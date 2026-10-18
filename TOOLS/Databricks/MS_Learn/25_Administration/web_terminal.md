---
id: "TOOLS/Databricks/MS_Learn/25_Administration/web_terminal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/web-terminal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable the web terminal

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/web-terminal)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable and manage the Azure Databricks web terminal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/web-terminal](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/web-terminal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use the [web terminal](<../18_Compute/web_terminal.md>) on your clusters, a workspace admin must enable the web terminal as follows:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Compute** tab.
3. Click the **Web terminal** toggle.

Note

After you enable the feature in the admin settings, you may need to wait a few minutes for the configuration value to propagate to all clusters. You also need to refresh your page for changes to take effect in your local session.

## Manage the web terminal per cluster

To prevent users from accessing a cluster using the web terminal:

- Do not grant any users CAN ATTACH TO permission.
- To enable notebook access but not web terminal, set the `DISABLE_WEB_TERMINAL=true` environment variable in the cluster configuration.

  ![Cluster config](<../_media/web_terminal_config_3a25b1_47f31c.png>)

## Auto termination

When you log out of an Azure Databricks workspace or the feature is disabled in a workspace, active web terminal sessions terminate within 2 minutes.

When a cluster owner removes another user's permission for CAN ATTACH TO on a cluster or the user is removed from the workspace, the user's active web terminal sessions terminate within 2 minutes.

## WAF configuration

If your Databricks deployment uses a Web Application Firewall (WAF), you must add the path `/driver-proxy/*` to its allow list.

## Requirements

Azure Databricks web terminal is available with a few exceptions as noted in [limitations](<../18_Compute/web_terminal.md#limitations>).
