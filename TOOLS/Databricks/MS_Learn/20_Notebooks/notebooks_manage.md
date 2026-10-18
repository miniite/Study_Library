---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebooks_manage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-manage)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, open, clone, rename, delete, and control access to Databricks notebooks using the workspace UI, the Databricks CLI, or the Workspace API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-manage](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can manage Databricks notebooks using the workspace UI, the Databricks CLI, or the Workspace API. The tasks on this page use the UI; for the other methods, see [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) and [the Workspace API reference](https://docs.databricks.com/api/workspace/introduction).

## Enable tabs for notebooks and files

For better navigation between workspace notebooks and files, enable the tabs experience. Go to **Settings > Developer**, scroll down to **Editor settings**, and under **General**, turn on **Tabs for notebooks and files**.

![Toggle on tabs for notebooks and files in developer settings.](<../_media/tabs_toggle_9208bd_ae6f86.png>)

The tabs experience allows for quick switching between open notebooks, queries, and files without having to navigate to the workspace file browser, or have multiple browser tabs open. You can also open and create notebooks in a new tab.

## Create a notebook

### Use the New button in the sidebar

To create a new notebook in your default folder, click **+ New** in the left sidebar and select **Notebook** from the menu.



Databricks creates and opens a new, blank notebook in the `Drafts` folder of your home workspace. After you name the notebook, it moves out of the `Drafts` folder into your home workspace folder. The default language is the language you most recently used. In workspaces enabled for Unity Catalog, the notebook automatically connects to serverless compute. Otherwise, the notebook is attached to the compute resource that you most recently used.

### Create a notebook in any folder

You can create a new notebook in any folder (for example, in the **Shared** folder) following these steps:

1. In the sidebar, click ![Workspace Icon](<../_media/workspace_icon_bfdcac_473078.png>) **Workspace**.
2. Right-click on the name of any folder and select **Create > Notebook**. A blank notebook opens in the workspace.

### Create a notebook in a new tab

If you have [tabs for notebooks and files enabled](#enable-tabs), you can also create a new notebook from any open workspace file by clicking the **+** icon to the right of the last tab.

![Switch between notebook and file tabs and create a new notebook.](<../_media/tabs_navigate_eb59a7_29e19a.gif>)

## Open a notebook

In your workspace, click a notebook to open it.

If you have tabs for [notebooks and files enabled](#enable-tabs), you can open a notebook in a new tab by clicking the **+** icon on the tabs bar or by clicking a notebook from the workspace browser on the left side panel.



## Clone a notebook

To clone a notebook:

1. With the notebook open, click **File** in the notebook toolbar, then click **Clone...**.
2. (Optional) Edit the new name for the notebook.
3. (Optional) Click **Browse** to change the workspace location to clone the notebook to. By default, the notebook is cloned to the same location as the current notebook.
4. (Optional) Uncheck **Include outputs** to exclude cell outputs from the cloned notebook. By default, outputs are included.
5. Click **Clone**.

Note

Cloning a notebook from the editor copies the notebook's source and, optionally, its cell outputs. To clone a notebook *job run* and also restore its Python variables and Spark session, use **Clone into new notebook** (or **Debug in new notebook** on a failed run) on the job run instead. See [Session restore for serverless jobs](<schedule_notebook_jobs.md#session-restore-serverless-jobs>).

## Delete a notebook

See [Work with folders and folder objects](<../05_Workspace_UI/workspace_browser.md#folders>) and [Manage workspace objects](<../05_Workspace_UI/workspace_objects.md#objects>) for information about how to access the workspace menu and delete notebooks or other items in the workspace.

## Copy notebook path or URL

To get the notebook file path or URL without opening the notebook, right-click the notebook name and select **Copy > Path** or **Copy > URL**.

## Rename a notebook

To change the title of an open notebook, click the title and edit inline or click **File > Rename**.

## Control access to a notebook

If your Azure Databricks account has the [Premium plan](https://databricks.com/product/pricing/platform-addons), you can use [Workspace access control](<notebooks_collaborate.md>) to control who has access to a notebook.

## Configure editor settings

To configure editor settings:

1. Click your username at the top right of the workspace and select **Settings** from the drop-down menu.
2. In the **Settings** sidebar, select **Developer**.

## View notebooks attached to a cluster

The **Notebooks** tab on the cluster details page displays notebooks that have recently been attached to a cluster. The tab also displays the status of the notebook, along with the last time a command was run from the notebook.

![Cluster details attached notebooks](<../_media/notebooks_bd9add_c41726.png>)
