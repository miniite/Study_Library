---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/workspace_browser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-browser"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace browser

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-browser)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create, view, and organize objects in the workspace browser.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-browser](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-browser); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With the workspace browser you can create, browse, and organize Azure Databricks objects, including notebooks, libraries, experiments, queries, dashboards, and alerts, in a single place. You can then share objects and assign permissions at the folder level to organize objects by team or project. You can also browse content in Databricks Git folders. The workspace browser introduces a contextual browser that allows you to browse content, including content in Git folders, from within a notebook.

## View objects in the workspace browser

You can view objects, including content in Git folders, in the workspace browser by clicking ![Workspace Icon](<../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar. Objects created outside the workspace browser (for example, from the query list page) are viewable, by default, in the **Home** folder, where you can organize them within subfolders if you want.

For more information about workspace objects, see [Introduction to workspace objects](<workspace_assets/_index.md>).

## Tree view of the workspace browser side panel (Public Preview)

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The tree view of the workspace browser side panel provides a flexible, tree-based view of your workspace folder hierarchy directly within the editor. It allows you to navigate, expand, and focus on folders while keeping your workspace tree steady, improving the multi-asset authoring experience.

![Tree view of the workspace browser side panel](<../_media/tree_view_c73e4c_ab6964.png>)

### Open an asset and navigate the tree

When you open an asset in the editor—whether from full-page search, the full-page workspace browser, the homepage, or another entry point—the workspace browser side panel automatically displays the parent folder of the asset and its contents in a tree view.

![Navigate the tree](<../_media/navigate_tree_2216d9_2c6185.png>)

**Expandable descendants**: You can expand any descendant folder in the tree without fully switching to that folder. Unlike the previous experience where only a single folder's contents were visible at a time, the tree view allows you to expand multiple folder levels simultaneously.

![Expandable descendants in the tree view](<../_media/expandable_descendents_58e3b2_e0801e.png>)

**Change the root of the tree**:

- To set the root of the tree to a descendant of the current root, click the focus icon next to the folder.

  ![Focus icon in the tree view](<../_media/focus_icon_70f3cd_b3834a.png>)

  ![Set the root to a descendant](<../_media/set_root_to_descendant_ff5003_66d301.png>)
- To set the root to an ancestor of the current root, click the current root folder to open a dropdown that lists its ancestors. Select the ancestor folder to set it as the root of your tree.

  ![Click the root folder to display the ancestor drop-down menu](<../_media/root_folder_23dfda_efaec9.png>)

  ![Root folder ancestor drop-down menu](<../_media/root_folder_drop_down_db0479_a1356f.png>)

  ![Set the root to an ancestor](<../_media/set_root_to_ancestor_0b3122_ab5e76.png>)

### Fixed tree behavior

The tree remains fixed unless you explicitly change it. Switching between soft tabs in the editor does not automatically update the tree to the parent folder of the active asset.

To update the tree to display the parent folder of the asset you are currently viewing, click the sync to tab icon in the side panel.

![Sync to tab](<../_media/sync_to_tab_icon_af9c5d_d2a145.png>)

## Work with folders and folder objects

Folders contain all objects within a workspace: notebooks, libraries, files (in Databricks Runtime 11.3 LTS and above), experiments, and other folders. Icons indicate the type of the object contained in a folder.

- To create a folder, from the workspace click **Create** and then select **Folder**.
- To view the contents of a folder, click on a folder name to open the folder,

  ![View contents of a folder](<../_media/view_folder_contents_836158_07ac68.png>)
- To share and grant permissions to all objects in a folder, right-click the folder and select **Share**. Enter the users, groups or service principals to which you want to share the folder and its objects, and then select the permission level. Click **Add**.

  ![Sharing folder](<../_media/sql_workspace_share_permissions_aeee64_4800c6.png>)
- To perform an action on a folder, right-click the folder or click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the object, then select a menu item.

  ![Open the folder actions menu](<../_media/perform_folder_action_fbe9d7_3d2bcf.png>)

### Special folders

An Azure Databricks workspace has three special folders: Workspace, Shared, and Users. You cannot rename or move a special folder.

#### Workspace root folder

To navigate to the Workspace root folder:

1. In the sidebar, click **Workspace**.
2. In the file hierarchy, click ![Workspace label](<../_media/workspace_218766_6ffd42.png>).

The Workspace root folder is a container for all of your organization's Azure Databricks static assets.

![Workspace Root](<../_media/workspace_folder_5ed921_dfb583.png>)

Within the Workspace root folder:

- ![Repos Icon](<../_media/repos_icon_b88206_0cb7f2.png>) **Repos** contains folders backed by Git repositories.
- ![Shared Icon](<../_media/shared_icon_820305_d43cca.png>) **Shared** is for sharing objects across your organization. All users have full permissions for all objects in Shared.
- ![Users Icon](<../_media/users_icon_a97a2f_790ff3.png>) **Users** contains a folder for each user.

By default, the Workspace root folder and all of its contained objects are *available to all users*. You can control who can manage and access objects by setting [permissions](<../26_Security_compliance/access_control/_index.md>).

#### User home folders

Each user has a *home folder* for their notebooks and libraries:

![Workspaces > Users contains each user's home folder.](<../_media/user_home_folder_c558e7_9be5a5.png>)

By default objects in this folder are private to that user.

Note

When you [remove a user](<../25_Administration/users/_index.md>) from a workspace, the user's home folder is retained. If you re-add a user to the workspace, their home folder is restored.

### Spaces

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

When you open a Git folder or bundle project in the editor, it becomes a space. A space is a saved editor setup that keeps the file browser focused on the project and remembers your open tabs. See [Organize your work with spaces](<../20_Notebooks/spaces.md>).

## Python unit testing features

Azure Databricks offers a suite of tools to discover, track, and execute Python unit tests directly in the workspace. See [Python unit testing in the workspace](<../06_Data_guides/python_unit_tests.md>).
