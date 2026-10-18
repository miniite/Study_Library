---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disable_upload_data_ui"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/disable-upload-data-ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable the upload data UI

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/disable-upload-data-ui)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable and disable the ability to upload local data files using the user interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/disable-upload-data-ui](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/disable-upload-data-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a workspace admin, you can manage your users' ability to upload data using the [upload data UI](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table).

This setting enables or prevents users from uploading data securely to a Delta table or Databricks File System (DBFS) directly from the homepage, the **Data** tab, or the **File** menu in a notebook. It also controls whether users can upload files to a Genie Agent. See [Upload a file to a Genie Agent](<../11_Genie/file_upload.md>).

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Security** tab.
3. Click the **Upload data using the UI** toggle.

This setting does not control [programmatic access](<../06_Data_guides/files_9adc0c/_index.md>) to the Databricks File System, for example through the DBFS command-line interface.
