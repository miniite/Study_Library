---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/per_workspace_urls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/per-workspace-urls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Per-workspace URLs

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/workspace/per-workspace-urls)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Azure Databricks workspace URLs and how to start using the unique per-workspace URL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/per-workspace-urls](https://learn.microsoft.com/en-us/azure/databricks/workspace/per-workspace-urls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In April 2020, Azure Databricks added a new unique per-workspace URL for each workspace. This per-workspace URL has the format

`adb-<workspace-id>.<random-number>.azuredatabricks.net`

The per-workspace URL replaces the deprecated regional URL (`<region>.azuredatabricks.net`) to access workspaces.

Important

Avoid using legacy regional URLs. They may not work for new workspaces, are less reliable, and exhibit lower performance than per-workspace URLs.

## Launch a workspace using the per-workspace URL

In the Azure portal, go to the Azure Databricks service resource page for your workspace and either click **Launch Workspace** or copy the per-workspace URL as displayed on the resource page and paste it into your browser address bar.

## Get a per-workspace URL using the Azure API

Use the Azure API [Workspaces - Get](https://learn.microsoft.com/en-us/rest/api/databricks/workspaces/get) endpoint to get workspace details, including per-workspace URL. The per-workspace URL is returned in the `properties.workspaceUrl` field in the response object.

## Migrate your scripts to use per-workspace URLs

Azure Databricks users typically write scripting or other automation that references workspaces in one of two ways:

- You create all workspaces in the same region and hardcode the legacy regional URL in the script.

  Because you need an API token for each workspace, you also have a list of tokens either stored in the script itself or in some other database. If this is the case, we recommend that you store a list of `<per-workspace-url, api-token>` pairs and remove any hardcoded regional URLs.
- You create workspaces in one or more regions and have a list of `<regional-url, api-token>` pairs either stored in the script itself or in a database. If this is the case, we recommend that you store the per-workspace URL instead of the regional URL in the list.

Note

Because both regional URLs and per-workspace URLs are supported, any existing automation that uses regional URLs to reference workspaces that were created before the introduction of per-workspace URLs will continue to work. Although Databricks recommends that you update any automation to use per-workspace URLs, doing so is not required in this case.

## Find the legacy regional URL for a workspace

If you need to find the legacy regional URL for a workspace, run `nslookup` on the per-workspace URL.

```bash
$ nslookup adb-<workspace-id>.<random-number>.azuredatabricks.net
Server:   192.168.50.1
Address:  192.168.50.1#53

Non-authoritative answer:
adb-<workspace-id>.<random-number>.azuredatabricks.net canonical name = eastus-c3.azuredatabricks.net.
Name: eastus-c3.azuredatabricks.net
Address: 20.42.4.211
```
