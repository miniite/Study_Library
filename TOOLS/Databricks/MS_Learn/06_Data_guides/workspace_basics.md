---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workspace_basics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/workspace-basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace files basic usage

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/workspace-basics)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the UI to create, upload, and edit workspace files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/workspace-basics](https://learn.microsoft.com/en-us/azure/databricks/files/workspace-basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the workspace UI to create, import, and edit workspace files.

Note

All files present in a repository are synced as workspace files automatically when you [clone a Git repository](<../23_Developers/git_operations_with_repos/_index.md>).

## Create a new file

You can create a new file in any Azure Databricks directory. Within the directory, click **Create** > **File**.

## Import a file

To import a file, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu within your directory and select **Import**. The import dialog appears. You can drag files into the dialog or click **browse** to select files.

![Import a file](<../_media/import_file_2fa20f_58c861.png>)

You can also drag and drop files directly into your workspace. This feature works in the main file browser and the workspace file browser side panel, which is accessible from notebooks, queries, and file editors.



Note

- Only notebooks can be imported from a URL.
- When you import a .zip file, Azure Databricks automatically unzips the file and imports each file and notebook that is included in the .zip file.
- You can import .whl files to use as libraries.

## Edit a file

To edit a file, click the filename in the workspace browser. The file opens and you can edit it. Changes are saved automatically.

When you open a Markdown (`.md`) file, the rendered preview is displayed by default. To edit a cell, double-click in the cell. To return to preview mode, click anywhere outside the cell.

The editor includes additional functionality such as autocomplete, multicursor support, and the ability to run code. For more information, see [Navigate the Databricks notebook and file editor](<../20_Notebooks/notebook_editor/_index.md>).

## Navigate between files in tabs

You can navigate between your workspace files and notebooks in tabs. To enable this feature, see [Enable tabs for notebooks and files](<../20_Notebooks/notebooks_manage.md#enable-tabs>).
