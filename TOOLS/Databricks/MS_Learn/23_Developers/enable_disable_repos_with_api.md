---
id: "TOOLS/Databricks/MS_Learn/23_Developers/enable_disable_repos_with_api"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/enable-disable-repos-with-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable or disable Databricks Git folders

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/enable-disable-repos-with-api)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable or disable Databricks Git folders using the Databricks CLI or REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/enable-disable-repos-with-api](https://learn.microsoft.com/en-us/azure/databricks/repos/enable-disable-repos-with-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Git folders are enabled by default for new workspaces. Workspace admins can enable or disable this feature using a notebook or the Databricks CLI.

## Use a notebook to enable or disable Git folders

To enable Git folders, import and run the following notebook in your workspace:

#### Enable a Databricks Git folder

[Get notebook](https://docs.databricks.com/notebooks/source/repos/turn-on-repos.html)

## Use the Databricks CLI to enable or disable Git folders

To enable Git folders:

```bash
databricks workspace-conf set-status --json '{"enableProjectTypeInWorkspace": "true"}'
```

To disable Git folders:

```bash
databricks workspace-conf set-status --json '{"enableProjectTypeInWorkspace": "false"}'
```
