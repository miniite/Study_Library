---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/workspace_assets/02_Share_a_file_folder_or_notebook_UR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-assets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to workspace objects - Share a file, folder, or notebook URL

[← Note about naming workspace assets](<01_Note_about_naming_workspace_assets.md>) · [overview ↑](<_index.md>) · section 2/2 of [Introduction to workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Get a high-level overview of the objects you can operate on in an Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-assets](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-assets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In your Azure Databricks workspace, URLs to workspace files, notebooks, and folders are in the formats:

**Workspace file URLs**

```
  https://<databricks-instance>/?o=<16-digit-workspace-ID>#files/<16-digit-object-ID>
```

**Notebook URLs**

```
  https://<databricks-instance>/?o=<16-digit-workspace-ID>#notebook/<16-digit-object-ID>/command/<16-digit-command-ID>
```

**Folder (workspace and Git) URLs**

```
  https://<databricks-instance>/browse/folders/<16-digit-ID>?o=<16-digit-workspace-ID>
```

These links can break if any folder, file, or notebook in the current path is updated with a Git pull command, or is deleted and recreated with the same name. However, you can construct a link based on the workspace path to share with other Databricks users with appropriate access levels by changing it to a link in this format:

```
  https://<databricks-instance>/?o=<16-digit-workspace-ID>#workspace/<full-workspace-path-to-file-or-folder>
```

Links to folders, notebooks, and files can be shared by replacing everything in the URL after `?o=<16-digit-workspace-ID>` with the path to the file, folder, or notebook from the workspace root. If you are sharing a URL to a folder, remove `/browse/folders/<16-digit-ID>` from the original URL as well.

To get the file path, open the context menu by right-clicking on the folder, notebook, or file in your workspace that you want to share and select **Copy URL/path** > **Full path**. Prepend `#workspace` to the file path you just copied, and append the resulting string after the `?o=<16-digit-workspace-ID>` so it matches the URL format above.

![Selecting the Copy URL path followed by Full path from a workspace folder's context menu.](<../../_media/workspace_copy_path_9c3fd5_6eeb3f.png>)

### URL formulation example #1: Folder URLs

To share the workspace folder URL `https://<databricks-instance>/browse/folders/1111111111111111?o=2222222222222222`, remove the `browse/folders/1111111111111111` substring from the URL. Add `#workspace` followed by the path to the folder or workspace object you want to share.

In this case, the workspace path is to a folder, `/Workspace/Users/user@example.com/team-git/notebooks`. After copying the full path from your workspace, you can now construct the shareable link:

```
  https://<databricks-instance>/?o=2222222222222222#workspace/Workspace/Users/user@example.com/team-git/notebooks
```

### URL formulation example 2: Notebook URLs

To share the notebook URL `https://<databricks-instance>/?o=1111111111111111#notebook/2222222222222222/command/3333333333333333`, remove `#notebook/2222222222222222/command/3333333333333333`. Add `#workspace` followed by the path to the folder or workspace object.

In this case, the workspace path points to a notebook, `/Workspace/Users/user@example.com/team-git/notebooks/v1.0/test-notebook`. After copying the full path from your workspace, you can now construct the shareable link:

```
  https://<databricks-instance>/?o=1111111111111111#workspace/Workspace/Users/user@example.com/team-git/notebooks/v1.0/test-notebook
```

Now you have a stable URL for a file, folder, or notebook path to share! For more information about URLs and identifiers, see [Get identifiers for workspace objects](<../workspace_details.md>).
