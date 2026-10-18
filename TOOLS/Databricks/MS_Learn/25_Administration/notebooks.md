---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage access to notebook features

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebooks)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable and disable the ability to download notebook results and the ability to version notebooks in Git.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebooks](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a workspace admin user, you can manage your users' access to notebook features as follows:

## Manage the ability to download results from notebooks

[Downloading results from notebooks](<../20_Notebooks/notebook_outputs/_index.md>) is enabled by default.

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Security** tab.
3. Click the **Notebook results download** toggle.

## Enable users to copy data to the clipboard from results table

Workspace admins can enable or disable the ability for users to copy tabular data to the clipboard from results tables.

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Security** tab.
3. Click the **Results table clipboard features** toggle.

## Enable users to export notebooks

Workspace admins can enable or disable the ability to export notebooks from the workspace:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Security** tab.
3. Click the **Notebook exporting** toggle.

## Enable users to download SQL query results

Workspace admins can enable or disable the ability for users to download [query results](<../09_Data_warehousing/results.md#query-results>).

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Security** tab.
3. Click the **SQL results download** toggle.

## Manage where notebook results are stored

You can choose to store all interactive notebook results in the root storage of your cloud account, rather than the Databricks-managed control plane default location where some notebook command results are stored. For details and instructions, see [Configure notebook result storage location](<notebook_results.md>).
