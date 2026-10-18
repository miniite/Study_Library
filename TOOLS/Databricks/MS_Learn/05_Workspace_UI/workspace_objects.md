---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/workspace_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace objects

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-objects)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to work with folders and other Azure Databricks workspace objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-objects](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The objects stored in the Workspace root folder are [folders](<workspace_browser.md#folders>), [Git folders](<workspace_assets/01_Note_about_naming_workspace_assets.md#git-folders>), [notebooks](<workspace_assets/_index.md>), [files](<../06_Data_guides/files_9adc0c/_index.md>) (in Databricks Runtime 11.3 LTS and above), [queries](<workspace_assets/01_Note_about_naming_workspace_assets.md#queries>), [dashboards](<workspace_assets/01_Note_about_naming_workspace_assets.md#dashboards>), [Genie Agents](<../11_Genie/genie_agents.md>), [alerts](<workspace_assets/01_Note_about_naming_workspace_assets.md#alerts>), and [experiments](<../15_Machine_learning/experiments/_index.md>). To perform an action on a Workspace object, right-click the object or click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the object.

![Object menu](<../_media/object_menu_256a4b_f734eb.png>)

From the drop-down menu you can:

- If the object is a folder:
  - Create a workspace object in the folder.
  - Import a [notebook or Databricks archive](<../20_Notebooks/notebook_export_import.md>).
- Clone the object. (Files cannot be cloned.)
- If the object is a notebook or a file, download the object.
- Copy the URL or full path to the object.
- Rename the object.
- Share the object and set permissions on the object.
- Move the object to another folder.
- Add the object to favorites.
- Move the object to Trash. See [Delete an object](#delete-object).

In addition to the procedures listed in this article, you can also do the following:

- Create a folder with the [databricks workspace mkdirs](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands) command in the Databricks CLI, the [POST /api/2.0/workspace/mkdirs](https://docs.databricks.com/api/workspace/introduction) operation in the Workspace API 2.0, and the [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_directory](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/directory).
- Create a notebook with the [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_notebook](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/notebook).
- Export a folder or notebook with the [databricks workspace export\_dir](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands) or [databricks workspace export](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands) commands in the Databricks CLI, and the [GET /api/2.0/workspace/export](https://docs.databricks.com/api/workspace/introduction) operation in the Workspace API 2.0. For comprehensive workspace data export guidance, see [Export workspace data](<../26_Security_compliance/export_workspace_data/_index.md>).
- Set permissions on the following workspace objects:
  - For notebooks, with the [PUT /api/2.0/preview/permissions/notebooks/{notebook\_id}](https://docs.databricks.com/api/workspace/permissions) or [PATCH /api/2.0/preview/permissions/notebooks/{notebook\_id}](https://docs.databricks.com/api/workspace/permissions) operations in the Permissions API 2.0.
  - For folders, with the [PUT /api/2.0/preview/permissions/directories/{directory\_id}](https://docs.databricks.com/api/workspace/permissions) or [PATCH /api/2.0/preview/permissions/directories/{directory\_id}](https://docs.databricks.com/api/workspace/permissions) operations in the Permissions API 2.0.

## Access recently used objects

You can access recently used objects by clicking ![Recents Icon](<../_media/recents_icon_826bfa_29dfb1.png>) **Recents** in the sidebar or the Recents column on the workspace landing page.

Note

The Recents list is cleared after deleting the browser cache and cookies.

## Move an object

To move an object, drag-and-drop the object, or click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the object and select **Move**:

![Move object](<../_media/move_drop_down_9aab1e_a34be3.png>)

## Delete an object

To delete an object, right-click the object or click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the object, then select **Move to Trash**. Contents of the **Trash** folder are deleted permanently after **30 days**.

To permanently delete an object in the Trash manually, right-click the object or click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the object, then select **Permanently delete**.

![Delete immediately](<../_media/trash_delete_e2ca2c_b1717b.png>)

You can permanently delete all objects in the Trash by clicking **Empty Trash**.

![Empty trash](<../_media/empty_trash_3e139a_07efa7.png>)

You can also delete objects with the [databricks workspace delete](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands) or [databricks workspace rm](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands) commands in the Databricks CLI, and the [POST /api/2.0/workspace/delete](https://docs.databricks.com/api/workspace/introduction) operation in the Workspace API 2.0.

Note

If you delete an object using the Databricks CLI or the Workspace API 2.0, the object doesn't appear in the Trash folder.

## Restore an object

To restore an object, drag-and-drop the object to another folder, or click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the object and select **Restore**:

![Restore object](<../_media/restore_object_37e983_7e9296.png>)
