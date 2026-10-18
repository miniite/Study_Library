---
id: "TOOLS/Databricks/MS_Learn/25_Administration/dbfs_browser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/dbfs-browser"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage the DBFS file browser

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/dbfs-browser)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable and disable the ability to browse data in the Databricks File System using the visual browser interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/dbfs-browser](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/dbfs-browser); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a workspace admin user, you can manage your users' ability to browse data in the Databricks File System (DBFS) using the [visual browser interface](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/file-browser).

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. Click the **DBFS File Browser** toggle to enable or disable the setting.

This setting does not control [programmatic access](<../06_Data_guides/files_9adc0c/_index.md>)
to the Databricks File System, for example through the DBFS command-line interface.
